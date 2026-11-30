# 09 — O que demonstrar e o que continua aberto

[Índice](../README.md)

## O que já foi registrado

- Rotação das duas fans por WFOV e confirmação humana em 24/08/2026.
- Curva inicial aproximada e necessidade de reafirmação do override.
- Hybrid com GPU dormindo/retomando por Runtime PM no histórico.
- Regressões para idade de amostras, transições GPU, falhas parciais, recuperação e identidade do processo.
- Correção de ACL NVIDIA e recuperação da leitura no incidente descrito.
- Na versão 4.2.2, testes de política/runtime aprovados e observação curta mantendo o mínimo no modo Silencioso.

Esses registros não são uma validação independente de segurança, nem garantem o mesmo resultado em outra instalação. Em 30/11, uma leitura passiva encontrou o serviço 4.2.2 ativo, sem reinícios, com sensores/RPM válidos; esse snapshot não substitui observação prolongada.

## Critérios úteis para o agente escolher sua validação

| Camada | Evidência relevante |
|---|---|
| Identidade | Modelo/BIOS, fonte dos sensores, topologia de GPU/saídas |
| Comando | Pedido, tentativa e aceitação/erro separados |
| Física | Aquisições novas dos dois tacômetros e resposta coerente |
| Temperatura | Origem, frescor, validade, bruta/filtrada e limite associado |
| Política | Picos breves, calor sustentado, emergência e falhas em todos os modos |
| GPU | Dormindo, resuming, ativa sem leitura, leitura válida e estado desconhecido |
| Inicialização | Serviço restrito com acesso correto, início frio e troca de alimentação |
| Recuperação | Falha parcial, perda de sensor, morte do daemon, lease e FANL sem sucesso falso |
| Uso real | Apps e monitores habituais, ruído percebido, carga e consumo |
| Sono | Teste separado e físico; operação acordada não basta |

Um mesmo RPM repetido pode ser uma nova aquisição legítima ou um cache velho; a sequência/idade decide. RPM positiva comprova rotação, não necessariamente a velocidade pedida, vazão suficiente ou queda térmica causada exclusivamente pela fan.

## Regressões que vale compreender

O conjunto anterior tinha testes para: consulta GPU lenta sem bloquear CPU; um job preso sem acúmulo; resultado atrasado de outra época; falha de inventário distinta de ausência; retorno FANL falho; escrita parcial em uma fan; expiração/renovação do lease; sensor antigo dentro de status novo; PID reaproveitado; primeira leitura da GPU após retomada; caminhos alternativos de aumento; picos repetidos; calor real sustentado e recuperação gradual.

Esses cenários podem ser reconstruídos independentemente. O teste C usava substitutos de ACPI/DMI/clock/workqueue e não exercitava concorrência real completa. Replays de temperaturas antigas com decisões novas não simulam a temperatura física futura.

## Questões abertas prioritárias

1. A nova pilha já expõe controle suportado upstream para este modelo?
2. A BIOS e a DSDT são as mesmas? Qual o TCC/offset efetivo atual?
3. Como reconciliar TCC histórico de 92 °C com a confirmação posterior de CPU 90–99 °C e corte imediato a 100 °C?
4. O firmware realmente sustenta resfriamento autônomo após FANL, sob carga e transições?
5. Fan-stop em frio é comportamento legítimo? O critério anterior de RPM positiva era conservador demais para esse caso?
6. O que significa RFOV=255? Quais condições tornam uma entrada em override aceitável?
7. Qual a associação física entre fans, dissipadores, CPU e GPU? Vale controlar comandos separadamente?
8. Qual o menor comando seguro e repetível? Há diferenças em bateria, tomada, temperatura e envelhecimento?
9. Como selecionar sensor e limites do SSD novo, sem dependência do Kingston removido?
10. O monitoramento interfere no repouso da RTX ou cria bloqueios em alguma transição?
11. A ACL funciona desde o boot frio real, sem depender de reinício ou nó já criado?
12. Quais mitigadores de GPE, sono, PCIe e energia continuam necessários?
13. Há aceitação acústica do proprietário e estabilidade durante uso prolongado?

Pendências não devem ser convertidas em requisitos de implementar a solução antiga. Elas identificam onde novas evidências têm maior valor.
