# 04 — NVIDIA, Runtime PM e monitores

[Índice](../README.md)

## Três conceitos diferentes

- **Modo de GPU:** disponibilidade/configuração de Intel e NVIDIA, por exemplo Hybrid ou Integrated.
- **Runtime PM da RTX:** estado dinâmico da GPU enquanto o computador está acordado.
- **Sono do notebook:** suspensão/hibernação do sistema inteiro, com outro conjunto de falhas históricas.

Na instalação investigada, Hybrid com Runtime D3 funcionou: a RTX podia dormir quando ociosa e voltar sob demanda. Isso não equivalia a Integrated ou à ausência física da RTX. Aplicações como FreeRDP/WinApps podiam despertá-la legitimamente.

A documentação NVIDIA explica que consumo também depende das funções PCI associadas, memória e uso por aplicações/monitores. Não deduzir economia apenas de um nome de modo ou de uma leitura pontual. Ver referências em [FONTES](../FONTES.md).

## Telemetria sem atrapalhar o controle térmico

Houve versões sem temperatura NVIDIA em hwmon. O leitor posterior preferia hwmon para temperatura quando disponível e usava nvidia-smi condicionado à GPU já ativa; também obtinha utilização.

O padrão anterior de consultas foi substituído por aquisição assíncrona: no máximo um subprocesso, saída limitada a 4096 bytes, limite de execução de 3 s e coleta sem espera bloqueante no ciclo de CPU/SSD. Um processo preso no driver em estado D pode não terminar imediatamente nem após SIGKILL; novas consultas não podem se acumular.

O código lia Runtime PM antes de consultar, não escrevia power/control para acordar a GPU e descartava cache/resultados de outra época. Isso evita consultas deliberadas enquanto suspensa; a leitura de estado e a abertura posterior do dispositivo não são uma transação atômica. Não apresentar isso como garantia absoluta de zero despertares.

Estados desconhecidos ou falha de inventário PCI não significam GPU ausente/fria. A dispensa térmica anterior só ocorria para ausência/suspensão confirmadas; a política também tratava suspending como dispensado, uma escolha a reavaliar.

## Despertar pode ser uma espera legítima

Foi reproduzida ventilação máxima indevida quando três polls sem resultado eram contados como três falhas durante resuming/primeira consulta ativa.

A correção anterior distinguia aquisição realmente pendente de erro. Contexto frio e suspensão observada podiam autorizar até 2 s em resuming e até 2 s após o primeiro active, com teto absoluto de 4 s. Não inventava temperatura, não zerava a contagem bruta e não reabria o prazo por oscilação de estado. Era uma solução particular, com grande parte da cobertura em simulação.

## Falha de acesso no boot

Em 10/10/2026 o serviço acumulou falhas de leitura com GPU fria, enquanto uma consulta administrativa externa funcionava. A sandbox fora configurada antes do nascimento de `/dev/nvidia0`. Um ExecStartPre com espera não resolvia uma ACL já montada.

Foram adotadas regras específicas `DeviceAllow=/dev/char/195:0 rw` e `/dev/char/195:255 rw`, preservando DevicePolicy=closed. A correção não ampliava acesso para todos os dispositivos. Essa solução e os identificadores devem ser reavaliados na pilha nova, conforme o manual systemd e a ABI aplicável.

## Saídas e transições

O painel interno foi identificado na Intel e o HDMI na NVIDIA. Portas USB-C/saídas externas exigem mapeamento próprio; não extrapolar o roteamento do HDMI para todas elas.

Houve deadlock durante tentativa de descarregar `nvidia_drm` em transições para Integrated, com tarefas D e impacto na sessão gráfica/ACPI. Hybrid foi mantido como baseline. Experimentos posteriores usaram um boot separado e sem remoção do driver ao vivo; uma preparação ou um único boot bem-sucedido não homologou o modo para uso geral.

Dynamic Boost/`nvidia-powerd`, perfil de energia da plataforma, escolha da GPU e comando das fans são camadas distintas. Validar também aplicações reais e monitores: uma GPU ocupada com vídeo/CUDA não precisa estar dormindo para que o sistema esteja correto.

Para suspensão/hibernação, evitar misturar integrações NVIDIA legadas e mecanismos novos do driver por inércia. O histórico chegou a usar driver Open com notifiers do kernel, mas isso não é prescrição para a versão instalada no futuro.
