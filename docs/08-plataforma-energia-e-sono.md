# 08 — ACPI, energia, sono e transporte

[Índice](../README.md)

## Tempestade gpe6F

Foi documentada uma tempestade de interrupções ACPI ligada ao GPE 0x6F, com IRQ 9, irq/9-acpi e workers ACPI consumindo recursos. A análise da DSDT/SSDT encontrou handler por nível `_L6F`, chamando AL6F/SL6F sem limpar a condição subjacente no AML estudado.

O evento principal do Embedded Controller declarava separadamente **0x6E**. Portanto, gpe6F e gpe6E não devem ser confundidos. O pino/componente físico responsável pela origem do 6F não foi demonstrado conclusivamente.

A mitigação histórica foi `acpi_mask_gpe=0x6f`, persistida nas imagens de boot. Isso não era a solução física das fans. Também não deve ser generalizado a outro modelo/firmware sem diagnóstico. Reativar o evento apenas como teste pode recriar a tempestade.

Uma mensagem isolada `ucsi_acpi ... PPM init failed` no boot é um problema distinto de uma tempestade recorrente de GPE. As funções USB-C/Power Delivery/modo alternativo não foram integralmente homologadas em todos os estados.

## Suspensão e retomada

Um ensaio real s2idle com LTS reproduziu perda de links PCIe, AX210 com ADVANCED_SYSASSERT/erro -110, leitor SD inacessível, reativação de gpe6F e tarefas críticas D. Também há histórico de falha de hibernação NVIDIA em pci_pm_freeze/nv_pmops_freeze.

O projeto passou a bloquear sono automático e tratou hibernação para transporte como experimento separado, com autorização de tentativa, condições e preservação de evidência. Sua preparação não representa retomada funcional demonstrada.

Existiam hooks para devolver o controle das fans antes do sono, reaplicar contenção GPE após retomada e só tentar retomar controle em kernel estável. Um kernel já degradado por tarefas D não deveria ser apresentado como recuperação normal.

**Tampa fechada ou tela apagada não significam notebook suspenso.** Houve observação de atividade e processamento com tampa fechada. Isso é especialmente importante para evitar presumir segurança de transporte em mochila.

## Alimentação, perfil e clocks

Houve CPU limitada a cerca de 200–400 MHz mesmo fria, com PROCHOT externo ativo. Um episódio melhorou após mudança da fonte de alimentação; outro permaneceu sem causa física isolada. Não concluir que o carregador é defeituoso por uma leitura isolada nem contornar o sinal por escrita de MSR.

Recuperar o controlador de fans não resolveu necessariamente esse throttling. `intel_pstate` powersave não significa frequência fixa baixa. Analisar clocks, temperaturas, perfil, alimentação e sinais de limitação como camadas diferentes.

O Omarchy mantinha configurações próprias para tomada e bateria além do perfil vivo. Alterar somente uma sessão do gerenciador de energia não comprovava persistência após reboot ou troca de alimentação. Performance ainda podia impor piso de ventilação.

## Validação futura

Uma nova BIOS/kernel/driver pode mudar as falhas acima. Validar primeiro o comportamento acordado, topologia e resfriamento; uma tentativa física de sono envolve risco de perda da sessão e não deve ser disparada por este documento. Não importar bloqueios, parâmetros de boot ou serviços antigos como se sua necessidade tivesse sido novamente provada.
