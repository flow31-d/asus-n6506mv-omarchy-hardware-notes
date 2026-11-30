# 01 — Hardware, contexto e confiança

[Índice](../README.md)

## Exemplar de referência

| Componente | Observação |
|---|---|
| Produto DMI | ASUS Vivobook Pro 15 N6506MV_N6506MV |
| Placa | N6506MV |
| BIOS | N6506MV.313, data DMI 13/10/2025 |
| CPU | Intel Core Ultra 9 185H, 16 núcleos / 22 threads |
| GPU integrada | Intel Arc, plataforma Meteor Lake |
| GPU dedicada | NVIDIA GeForce RTX 4060 Laptop |
| Ventoinhas físicas monitoradas | Duas |
| Wi-Fi envolvido nos incidentes de retomada | Intel AX210/AX1675 |
| SSD usado como sensor no controlador anterior | Kingston SKC3000S1024G, seleção por serial |

Produto, placa e BIOS foram lidos novamente em 30/11/2026. CPU e GPUs correspondem ao inventário histórico do exemplar. A configuração comercial pode variar entre unidades da mesma família. Seriais únicos e topologia de dados foram omitidos da publicação.

Omarchy 4.5.0-3 foi registrado no trabalho de 26/11. O controlador 4.2.2 e as fontes locais correspondentes foram consultados em 30/11. Essas versões não são uma prescrição para a instalação nova.

## Como interpretar a documentação

1. **Observação histórica:** resultado de um ensaio ou leitura na instalação anterior.
2. **Comportamento da implementação:** regra encontrada no código, que não é automaticamente uma propriedade física.
3. **Teste simulado:** reprodução controlada de um defeito ou contrato sem exercício do hardware real.
4. **Questão aberta:** resultado ainda não demonstrado ou que depende da nova pilha.

O histórico foi produzido no próprio computador. Como a migração adota a premissa de possível comprometimento root, ele não oferece uma atestação independente de integridade. Até os fatos de hardware devem ser reconfirmados no novo ambiente confiável.

## Particularidades que afetam a reconstrução

- O módulo anterior validava fabricante, produto, placa e BIOS exata. Seu suporte não se estende automaticamente a outro firmware.
- Os sensores e caminhos `hwmonN`, dispositivos NVMe e nomes DRM/PCI não devem ser considerados índices estáveis entre instalações.
- O SSD do novo sistema pode ser diferente do SSD obrigatório no código anterior.
- O notebook pode ser usado com monitores externos e aplicações que despertam a RTX.
- O histórico de GPU e sono contém falhas reais; uma versão nova pode corrigir parte delas. A existência de um workaround antigo não demonstra que ele continue necessário.

Fontes públicas de especificação e documentação estão em [FONTES](../FONTES.md).
