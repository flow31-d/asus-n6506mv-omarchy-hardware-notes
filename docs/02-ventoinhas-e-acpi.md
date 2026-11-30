# 02 — Controle físico das ventoinhas e ACPI

[Índice](../README.md)

## Descoberta principal

No firmware de referência, a investigação identificou os métodos abaixo. Os caminhos são conhecimento histórico específico do N6506MV.313; não são comandos para execução indiscriminada.

| Papel | Caminho / assinatura |
|---|---|
| Escrever override | `\_SB.PC00.LPCB.EC0.WFOV(fan, valor)` |
| Ler override | `\_SB.PC00.LPCB.EC0.RFOV(fan)` |
| Tacômetro da fan 0 | `\_SB.PC00.LPCB.EC0.F0TS` |
| Tacômetro da fan 1 | `\_SB.PC00.LPCB.EC0.F1TS` |
| Solicitar perfil do firmware | `\_SB.ATKD.FANL(modo)` |

Os índices físicos utilizados foram 0 e 1. Na análise da DSDT, RFOV usava comando EC 0x83 e WFOV usava 0x84. Isso não justifica escrever diretamente em offsets arbitrários do EC.

Foram documentados FANL(1) como Quiet/Whisper, FANL(2) como Performance e FANL(3)/FANL(0xFF) como full fan na lógica AML. O simples aceite de FANL(3) não havia produzido rotação física comprovada. O código posterior mapeava também Balanced para FANL(0); sua semântica precisa ser conferida na DSDT atual, não inferida pelo nome.

## Por que os caminhos usuais confundiram a investigação

- O kernel/firmware original não oferecia `pwm*` e `fan*_input` utilizáveis para este controle.
- Os cinco objetos `\_TZ_.FAN0` a `FAN4` são objetos lógicos de cooling, não cinco ventoinhas físicas.
- `cur_state=1`, estado D0 e troca de platform_profile foram aceitos sem provar o acionamento físico pretendido.
- A zona das fans permanecia aproximadamente em 27,8 °C, abaixo de seus trips.
- O primeiro acionamento inequívoco foi obtido por WFOV, confirmado pelos dois tacômetros e pelo proprietário em 24/08/2026.

Essas limitações descrevem a pilha antiga. Verifique se a instalação nova já possui suporte upstream melhor antes de escolher a integração.

## Conversão dos tacômetros

A relação validada no projeto foi:

`RPM = 0x001c8402 / (tach × 2)`

O valor bruto é de 16 bits. Códigos 0 e 65535 não comprovam rotação: o backend os traduzia para RPM zero. Sucesso na leitura ACPI, validade da amostra e rotação positiva são propriedades diferentes.

Cada fan tinha aquisição independente, sequência, idade monotônica e contador de erros. Uma falha na primeira não deveria esconder o estado da segunda. Uma sequência de lote permitia rejeitar leituras atravessadas por atualização.

## Caracterização física histórica

| Comando bruto WFOV | Fan 0, aproximadamente | Fan 1, aproximadamente |
|---:|---:|---:|
| 96 | 1.249 RPM | 1.495 RPM |
| 128 | 1.636 RPM | 1.975 RPM |
| 160 | 1.992 RPM | 2.420 RPM |
| 208 | 2.458 RPM | 3.033 RPM |
| 255 | 2.920 RPM | 3.635 RPM |

Foi observada necessidade de espera de cerca de três segundos após retorno FANL antes de certas transições. O firmware sobrescrevia o override em aproximadamente um segundo; o backend passou a reafirmá-lo periodicamente durante uma autorização de duração limitada.

O controlador aplicava o mesmo comando às duas fans. Valores brutos não são percentuais de RPM, não comprovam curva linear e não mapeiam automaticamente fan 0 à CPU e fan 1 à GPU. Os degraus intermediários posteriores não possuem todos uma caracterização física equivalente à tabela.

## Pontos deliberadamente não resolvidos

O menor comando adotado era 96; não está demonstrada operação segura abaixo disso. A leitura RFOV igual a 255 era recusada por uma guarda conservadora, com semântica ainda não esclarecida. FANL aceito não comprova refrigeração autônoma sustentada. Consulte [proteção](07-protecao-e-recuperacao.md) e [questões abertas](09-validacao-e-questoes-abertas.md).
