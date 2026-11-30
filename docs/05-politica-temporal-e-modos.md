# 05 — Política temporal e modos anteriores

[Índice](../README.md)

Esta é uma descrição da implementação 4.2.2, não uma arquitetura exigida para a reconstrução.

## Divisão anterior

- `asuso_ec_fan_test`: módulo 0.3/interface 2, acesso estreito a ACPI e observação dos tacômetros.
- `asuso-thermal-controller`: daemon 4.2.2, leitura de sensores e política temporal.
- `asuso-fan-control`: helper com ações delimitadas e confirmação do estado.
- `flowdig.thermal`: plugin de interface, consumidor de status/histórico.

O serviço escrevia status e histórico em runtime. Seleção de modo era persistida separadamente. A interface não precisava repetir a consulta física NVIDIA por conta própria.

## Preferências e proteções

Existiam Smart, Silencioso, Normal, Turbo e Firmware. O modo solicitado, o modo efetivo, a demanda térmica e a proteção sobreposta eram campos separados.

Degraus adotados: 96, 112, 128, 144, 160, 184, 208, 232 e 255. Silencioso tinha piso 96, Normal 160 e Turbo 255. Performance impunha piso 160 e recusava Silencioso como comportamento efetivo. O comando de modo manual não permitia burlar calor crítico ou falha de sensor.

No Silencioso fora de Performance, a versão 4.2.2 deixava de antecipar subida por média/tendência quando frio. Mantinha guardas de calor sustentado, emergência e leitura inválida. Normal também podia subir quando a demanda térmica superasse seu piso.

## Tempo, filtros e oscilações

- Amostragem usual de CPU: 1–2 s, conforme estado.
- SSD: intervalos de 4 ou 10 s.
- Consulta GPU ativa: usualmente 10 s, com intervalo menor quando quente.
- Filtro exponencial com constante temporal de 8 s, calculado pelo tempo decorrido.
- Tendência calculada por tempo numa janela de até 90 s, com contexto mínimo de 30 s.
- Uma pausa longa, leitura inválida ou interrupção de continuidade não cria tempo de estabilidade artificial.
- A redução era gradual; frio confirmado permitia passos mais rápidos que um estado ainda quente.

A filtragem não substituía guardas em leituras brutas. Na prática, um caminho filtrado ainda acelerava as fans após a primeira correção de picos: foi necessária outra revisão para remover essa antecipação no modo Silencioso.

## Falhas e recuperação

Na lógica posterior, uma falha transitória de sensor requerido preservava ou elevava o comando, com piso protetor. Falhas persistentes/idade excessiva podiam solicitar 255. O intervalo pendente de retomada GPU era uma exceção estreita e não autorizava reduzir comando.

Uma emergência gerava estado de recuperação, que exigia dados válidos e estabilidade antes de reduzir. Reiniciar o serviço não deveria inserir um cooldown longo artificial. O algoritmo também precisava manter o aquecimento real prioritário sobre a preferência acústica.

Os limites exatos e sua relação com TCC estão em [sensores](03-sensores-e-limites.md). Valores antigos de curvas publicados em notas de agosto, setembro e novembro não devem ser misturados como se fossem uma única versão.

## Efeito da carga

Picos breves e calor sustentado são casos distintos. Restic e um renderer de navegador chegaram a coincidir com consumo significativo de CPU e aquecimento real. O pedido de silêncio não autorizava enfraquecer proteção para esconder carga.

Prioridade (`Nice`, pesos de CPU/I/O) não é quota. Um processo auxiliar fora do cgroup do serviço pode escapar à quota desse serviço. Mudanças temporárias de energia/quota precisam ser registradas; não presumir que uma tentativa aguardando autenticação foi aplicada.
