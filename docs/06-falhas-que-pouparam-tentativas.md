# 06 — Falhas já reproduzidas

[Índice](../README.md)

O histórico orienta hipóteses. Não substitui confirmar a causa do episódio atual.

| Sintoma | Descoberta anterior | Informação que evita repetir a investigação |
|---|---|---|
| Cooling devices aceitam ativação | Estado lógico aceito sem rotação demonstrada | Correlacionar com dois tacômetros físicos |
| Perfil Performance/FANL aceito, fans sem resposta comprovada | O caminho lógico não bastava | WFOV foi o caminho físico validado |
| Override parece durar pouco | Firmware o sobrescrevia após cerca de 1 s | Considerar disputa pelo controle e ciclo de vida do override |
| Cinco fans encontradas no sysfs | Objetos lógicos ACPI | Existem duas fans físicas monitoradas |
| CPU quente, zona de fan fria | Zona cerca de 27,8 °C e outros sensores com semântica própria | Conferir origem do sensor |
| Sensor SSD desaparece após migração | Seleção rígida por serial do Kingston | Rever dependência de sensor e identidade |
| GPU fria, fans em 255 | Falha de acesso dentro da sandbox no boot | Consulta externa bem-sucedida não prova ACL interna correta |
| Aumentar sleep de startup não resolve ACL | Isolamento preparado antes do ExecStartPre | Verificar criação dos nós e momento da configuração |
| Rajada ao abrir aplicação que usa RTX | Polls antes da primeira temperatura tratados como falhas | Distinguir consulta pendente, resuming e erro real |
| GPU desperta após longa suspensão e parece desatualizada imediatamente | Idade da época anterior reaproveitada | Encerrar a época anterior; não ressuscitar cache |
| Supervisão da CPU atrasa por consulta GPU | Operação GPU bloqueante | Aquisição independente e limitada; um job preso não pode se multiplicar |
| Remover NVIDIA trava a sessão | Deadlock em rmmod nvidia_drm | Transição de modo não é operação inocente |
| Primeira correção de picos não silencia tudo | Tendência/temperatura filtrada ainda elevava demanda | Examinar todos os caminhos de subida, não só emergência |
| Fans continuam altas depois de esfriar | Recuperação/histerese ou dados inválidos | Ver razão, idades e modo efetivo antes de reiniciar |
| Serviço ativo e dados antigos parecem atuais | Cache de outro boot/processo | Conferir instância e tempo monotônico, além de RPM |
| Fans normais e CPU a 200–400 MHz | PROCHOT externo observado mesmo com CPU fria | Investigar alimentação/sinal externo; recuperar fan não corrigiu os clocks |
| Sessão trava durante cópia | Houve contenção I/O demonstrada, sem prova de causa exclusiva da interface | Correlacionar PSI por cgroup, disco, gráficos e horário do sintoma |
| Wi-Fi/SD somem após suspensão | Falha ampla de retomada PCIe | Não atribuir automaticamente ao controlador de fan |

## Evidência da revisão acústica

Na revisão 4.2.1, CPU bruta de 49 °C com filtrada perto de 53 °C e tendência positiva ainda produzia comando 112 no modo Silencioso. A 4.2.2 removeu essa antecipação específica.

Foram registrados 35 testes de política e 161 de runtime aprovados, além de autoteste. Uma observação real de 50 s manteve comando 96 e aproximadamente 1.179–1.221 / 1.460–1.519 RPM, com CPU chegando a 67 °C. Esses resultados não demonstram aceitação acústica final ou estabilidade sob toda carga prolongada.

Uma subida posterior coincidiu com calor real sustentado durante backup. A proteção não devia ser removida para esconder esse caso. Correlação entre processo e pico, especialmente medida depois da detecção, não é prova de causalidade exclusiva.

## Não mascarar o diagnóstico

Dados inválidos não devem virar temperatura zero. Fans altas por proteção não provam fan defeituosa. Serviço reiniciado não comprova que a causa física foi corrigida. Estado D não é resolvido com garantia por timeout/SIGKILL. Não desativar BD-PROCHOT, trips ou proteções de hardware para tornar a interface aparentemente normal.
