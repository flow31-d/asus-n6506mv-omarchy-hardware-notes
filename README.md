# ASUS N6506MV no Omarchy — conhecimento para reconstrução

Briefing em português para um agente reconstruir, em uma instalação limpa, o controle das duas ventoinhas e a integração com a NVIDIA de um **ASUS Vivobook Pro 15 N6506MV**.

O objetivo é poupar a redescoberta de interfaces, falhas e limitações já investigadas. O agente tem liberdade para escolher arquitetura, ferramentas e interface. Os números históricos ajudam a comparar resultados; não são uma receita universal nem limites de fábrica homologados.

**Referência temporal: 30/11/2026.** As observações vêm de um exemplar com BIOS `N6506MV.313`. O sistema anterior é considerado potencialmente comprometido em nível root como premissa de migração; isso não é uma conclusão de infecção. Este repositório contém somente documentação revisada para publicação, sem o instalador, executáveis, credenciais ou imagens do sistema anterior.

## Comece aqui

1. Entregue ao novo agente o [prompt de entrada](PROMPT-PARA-O-AGENTE.md).
2. Leia [hardware e contexto](docs/01-hardware-e-contexto.md), [interface física das ventoinhas](docs/02-ventoinhas-e-acpi.md) e [sensores e limites](docs/03-sensores-e-limites.md).
3. Consulte [NVIDIA](docs/04-nvidia-e-monitores.md), [falhas reproduzidas](docs/06-falhas-que-pouparam-tentativas.md) e [questões abertas](docs/09-validacao-e-questoes-abertas.md) antes de formular hipóteses.

## As descobertas de maior valor

- Existem **duas fans físicas**, apesar dos cinco objetos lógicos ACPI de fan.
- O caminho que produziu rotação física foi `WFOV`, com leitura independente de `F0TS/F1TS`; comandos lógicos aceitos anteriormente não comprovavam rotação.
- O firmware sobrescrevia o override após aproximadamente um segundo.
- O controlador anterior exigia um **Kingston específico pelo serial**. Retirá-lo sem redesenhar essa dependência pode provocar proteção por sensor ausente.
- A consulta NVIDIA precisou ser assíncrona e consciente de Runtime PM. Uma GPU fria também já pareceu sem sensor por uma falha de permissão no serviço.
- Houve deadlock ao descarregar `nvidia_drm`, e falhas reais de retomada PCIe. Esses históricos não são prova de que toda versão futura falhará.
- Foi registrado **TCC efetivo de 92 °C**; os limiares posteriores de software precisam ser reconciliados com essa informação, não copiados como limites de fábrica.
- Aceitação de `FANL`, RPM positivas e refrigeração autônoma sustentada pelo firmware são evidências diferentes.

## Mapa

| Assunto | Documento |
|---|---|
| Hardware, datas e níveis de confiança | [01](docs/01-hardware-e-contexto.md) |
| ACPI, tacômetros, curva medida e override | [02](docs/02-ventoinhas-e-acpi.md) |
| Sensores reais, constantes, cache e TCC | [03](docs/03-sensores-e-limites.md) |
| NVIDIA, energia e saídas de vídeo | [04](docs/04-nvidia-e-monitores.md) |
| Política temporal e modos anteriores | [05](docs/05-politica-temporal-e-modos.md) |
| Falhas já reproduzidas e diagnósticos úteis | [06](docs/06-falhas-que-pouparam-tentativas.md) |
| Camadas de proteção, privilégios e recuperação | [07](docs/07-protecao-e-recuperacao.md) |
| GPE, energia, sono e transporte | [08](docs/08-plataforma-energia-e-sono.md) |
| Evidência física, regressões e perguntas abertas | [09](docs/09-validacao-e-questoes-abertas.md) |
| Migração limpa e dependências de dados | [10](docs/10-migracao-e-preservacao.md) |
| Decisões e evolução histórica | [11](docs/11-historico-e-preferencias.md) |
| Procedência e referências primárias | [FONTES](FONTES.md) |

O repositório não representa certificação do fabricante, implementação mantida de driver ou garantia de segurança do host anterior. Datas, versões e resultados locais devem permanecer associados ao seu contexto.
