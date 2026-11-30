# 03 — Sensores, cache e limites térmicos

[Índice](../README.md)

## Os sensores têm significados diferentes

| Fonte | Conhecimento obtido |
|---|---|
| coretemp, Package id 0 | Temperatura interna do pacote; principal entrada da política anterior |
| coretemp, Core N | Temperaturas por núcleo; média baixa não exclui um núcleo muito quente |
| x86_pkg_temp | Outra interface do domínio do pacote, não termômetro independente |
| ACPI THRM | Leitura mediada pelo EC; podia saturar em 96 °C |
| ACPI THM2 | Na DSDT estudada retornava normalmente constante de 35 °C |
| Zona ACPI das fans | Observada aproximadamente em 27,8 °C, sem acompanhar o aquecimento relevante |
| NVMe Composite | Sensor usado no Kingston, após conferir identidade e rótulo |
| Kingston Sensor 2 | Apresentou valores persistentes elevados; não foi tratado como equivalente ao Composite |
| NVIDIA | Temperatura por hwmon quando disponível ou consulta condicionada ao estado ativo |

Não inferir temperatura interna pela carcaça fria. Uma base refrigerada externa participou de alguns ensaios: ruído e queda térmica isolados não atribuem efeito às fans internas.

No mapeamento anterior, THRM publicava passive/critical de aproximadamente 96/97 °C. Se a leitura satura em 96 °C, ela sozinha não prova que a temperatura física esteja abaixo desse valor. Valores sentinela inválidos em interfaces térmicas também não são limites físicos.

## Divergência importante: TCC medido e política posterior

Em 27/09/2026 foi registrada leitura somente leitura de IA32_TEMPERATURE_TARGET = `0x126e0000`: alvo nominal 110 °C e offset 18 °C, resultando em **TCC efetivo de 92 °C**. O registro de implantação relacionou isso à manutenção da proteção então existente a 90 °C.

Posteriormente, para reduzir resposta a picos breves, a versão 4.2.2 tinha:

| Entrada | Regra lida no código posterior |
|---|---|
| CPU >= 100 °C | Proteção imediata |
| CPU entre 90 e 99 °C | Confirmação de calor por pelo menos 2 s de aquisições, com regras de continuidade |
| SSD Composite >= 70 °C | Proteção imediata |
| GPU >= 87 °C | Proteção imediata |
| Calor sustentado | Guardas a partir de CPU 75 / SSD 63 / GPU 78 °C |

**Essa tabela descreve decisões de software; não homologa a sua segurança.** O material revisto não resolve a adequação completa da mudança posterior frente ao TCC efetivo anteriormente documentado. O novo agente precisa reconciliar firmware, TCC/offset atual, comportamento térmico e objetivo acústico. Não tomar 100 ou 110 °C como seguro apenas pela especificação nominal do processador. Não desabilitar proteções de hardware para reduzir ruído.

A origem da medição é um registro histórico local, não uma leitura independente repetida no sistema limpo. Consultar manuais oficiais Intel e a implementação do coretemp correspondente à nova pilha.

## Frescor e identidade importam tanto quanto o valor

- Descobrir coretemp/rótulo do pacote; `hwmon6`, por exemplo, não é um identificador persistente.
- O coretemp tinha cache de aproximadamente um segundo no contexto investigado. Reler rapidamente não garante aquisição nova.
- Cache GPU conserva o instante da aquisição original; consultar o cache não renova a temperatura.
- Suspensão/ausência da GPU encerra a época de aquisição. Um resultado atrasado de antes dessa transição não pode reaparecer como novo.
- O código antigo tolerava temperatura requerida por até 15 s e tacômetros no daemon por até 3,5 s. Esses são contratos daquele software, não propriedades do sensor.
- Contadores de eventos de throttling não medem automaticamente sua duração nem devem ser somados entre CPUs como eventos independentes.

## SSD do sistema novo

O leitor anterior exigia um serial exato de Kingston e o rótulo Composite. Sem esse disco, retornava sensor ausente, que podia elevar a ventilação ao máximo. A migração para outro SSD exige redescobrir o que será monitorado, os limites adequados e a relação desse sensor com o resfriamento disponível.
