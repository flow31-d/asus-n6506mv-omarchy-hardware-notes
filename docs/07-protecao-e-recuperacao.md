# 07 — Proteção, privilégios e recuperação

[Índice](../README.md)

## Contrato do backend anterior

O módulo 0.3/interface 2 oferecia observação independente do override. `observe_only` lia os dois tacômetros sem escrever WFOV/FANL ao carregar. Módulo presente não significava controle manual ativo.

Os estados distinguiam pedido de comando, última tentativa enviada e último comando ACPI aceito. `applied_duty` não era readback de PWM nem RPM. Após falha parcial de escrita, o estado preservava a incerteza em vez de declarar sucesso.

O lease era armado antes das escritas. Ao vencer, o monitor deixava de reafirmar o comando expirado e solicitava retorno FANL. Uma renovação concorrente com expiração era tratada no código. Os testes não exercitavam toda a concorrência real de workqueues.

Falha de FANL mantinha estado incerto, com até três tentativas espaçadas por dois segundos. A saída do módulo não podia vetar unload: uma falha final era registrada como UNCONFIRMED. A ausência posterior do módulo não comprovava entrega segura ao firmware.

## Entrega ao firmware tem três níveis

1. Chamada ACPI aceita.
2. RPM novas e positivas observadas após a entrega.
3. Resfriamento autônomo suficiente sob cargas e transições relevantes.

O daemon exigia cerca de 10 s de RPM para publicar firmware observado. Isso atingia o segundo nível; não certificava o terceiro. Ausência de confirmação podia persistir Smart e retomar proteção, evitando repetir um ensaio Firmware falho a cada restart.

É possível que um firmware saudável permita fan-stop quando frio. O contrato anterior exigia RPM positivas para confirmar e podia rejeitar esse comportamento. Esse critério conservador deve ser compreendido, não confundido com uma lei física.

## Estado confiável do software

O helper verificava schema, capacidades, sequência, idade monotônica, boot, PID e instante de criação do processo. Um arquivo recente não tornava uma amostra velha recente; as idades eram combinadas. Os dois tacômetros tinham validade independente.

A interface separava pedido recebido, modo aplicado e pedido sobreposto por proteção. Um recover exigia temperaturas conhecidas, limites frios, serviço vivo, thermald, tacômetros e uma nova instância real, com cooldown. Reinício solicitado sem nova confirmação não era sucesso.

## Watchdogs e limites

O serviço tinha watchdog de 30 s, sinalizado depois do ciclo completo; o módulo tinha lease de 900 s com renovação a cada 60 s. Esses tempos eram decisões conservadoras do projeto, em parte porque a autonomia do firmware não estava plenamente demonstrada.

Travamento do kernel, AML/EC ou driver pode ultrapassar a capacidade de um watchdog de software. O código tentava proteção máxima em determinados erros; isso também não garante resultado físico se o caminho de atuação falhar.

O daemon lia se thermald estava ativo. Na implementação revisada, essa leitura aparecia no status e nos gates de recuperação; não era uma garantia de que perder thermald sempre acionaria uma emergência própria. Não superestimar essa camada.

## Privilégios e manutenção

O uso normal dos modos era feito por helper de argumentos delimitados, sem senha persistida. A política systemd restringia dispositivos, filesystem e capacidades; ainda havia CAP_SYS_MODULE, um privilégio relevante que precisa ser justificado no novo desenho.

O instalador histórico estava bloqueado e misturava uma versão antiga do módulo com sono/GPE. Não é um instalador atual. Na reconstrução limpa, compilar/revisar fontes no ambiente novo; não transplantar módulos `.ko`, binários, autorizações amplas ou hooks do sistema suspeito.

Após mudanças de kernel, firmware ou driver, compatibilidade DKMS/assinatura e comportamento físico são verificações distintas. Atualizações do Omarchy e sua geração de boot devem seguir a integração oficial correspondente à versão nova, sem copiar instruções antigas de initramfs por inércia.
