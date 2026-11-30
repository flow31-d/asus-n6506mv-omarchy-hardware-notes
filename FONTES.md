# Procedência, referências e limites

[Índice](README.md)

## Material revisto para esta publicação

O briefing foi escrito a partir da conversa fornecida no trabalho, registros temáticos locais e leitura estática das fontes do controle térmico. A publicação não inclui esses acervos privados completos.

| Grupo de origem privado | O que sustentou neste briefing |
|---|---|
| Projeto de controle térmico, evidências de 24/08 | Métodos ACPI, primeiro acionamento, curva física e sobrescrita do override |
| Fontes do módulo 0.3/interface 2 | Guardas DMI/BIOS, lease, tacômetros, erros parciais e retorno FANL |
| Fonte do daemon 4.2.2 e helper | Identificação do Kingston, modos, filtros, limiares, épocas GPU e confirmação de estado |
| Unidades systemd e incidente de ACL de 10/10 | Privilégios, nós NVIDIA no boot e ordem da sandbox |
| Implantação de 27/09 e revisão de sensores | TCC/offset, semântica das zonas ACPI e limites de interpretação |
| Regressões e relatos de 28/09, 02/10 e 08/10 | Cache GPU, aquisição assíncrona e espera limitada de retomada |
| Correções de 26/11 | Picos breves, caminho residual de tendência, comportamento Silencioso e limites da observação |
| Projeto de estabilidade de energia e sono | GPE6F, falhas PCIe, Integrated, hibernação e tampa |
| Registros de migração, backup e preservação | Hipótese root, custódia, cobertura incompleta e dependências entre mídias |

Uma consulta passiva em 30/11 encontrou igualdade de bytes entre fontes locais e arquivos instalados para daemon, helper, unidade e fonte DKMS. Isso sustenta a descrição da implementação encontrada, não integridade independente contra root.

Os testes antigos foram lidos como documentação de regressões. Eles não foram executados nem o hardware foi comandado para preparar esta publicação. Suas contagens/resultados se referem aos registros datados, não a uma nova homologação.

## Referências públicas primárias

- [ASUS — especificações da família Vivobook Pro 15 N6506](https://www.asus.com/laptops/for-home/vivobook/asus-vivobook-pro-15-oled-n6506/techspec/): contexto comercial; não substitui DMI do exemplar.
- [Linux — coretemp](https://docs.kernel.org/hwmon/coretemp.html): sensores DTS de pacote/núcleos e interfaces publicadas.
- [Intel — Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html): referência para registros de temperatura/limitação; escolher volume/revisão/modelo adequados.
- [NVIDIA — Runtime D3, manual do driver 580.95.05](https://download.nvidia.com/XFree86/Linux-x86_64/580.95.05/README/dynamicpowermanagement.html): mecanismo e dependências de energia. A versão do link não afirma qual driver estará instalado no sistema novo.
- [systemd — controle de recursos e DeviceAllow](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html#DeviceAllow=): restrição de acesso a dispositivos e resolução de regras. Conferir documentação da versão em uso.
- [Linux — números de dispositivos](https://docs.kernel.org/admin-guide/devices.html): referência para identidades de dispositivos; não generalizar major/minor para qualquer plataforma.
- [Omarchy — instalação oficial](https://omarchy.org/manual/getting-started/): procedimento atual, escolha de disco e instalação.
- [Omarchy ISO — verificação do download](https://github.com/omacom/omarchy-iso/blob/quattro/README.md#verify-the-download): referência de verificação; conferir conteúdo atual e origem confiável.
- [Restic — restauração](https://restic.readthedocs.io/en/stable/050_restore.html): diferença entre existência de backup e sua recuperação.

Referências consultadas/reunidas em 30/11/2026. Páginas latest e branches podem mudar. Para implementar, o agente deve registrar versões/commits das fontes efetivamente usadas.

## Limite de confiança e publicação

Os fatos particulares do exemplar se apoiam em registros locais, não em homologação ASUS/NVIDIA. As fontes públicas fundamentam mecanismos gerais; não provam que uma chamada ACPI seja segura neste notebook ou que o host anterior esteja íntegro.

A publicação foi escrita como documentação nova e minimizada. Não contém conversa bruta, senhas, tokens, chaves, configuração de acesso, identificação única de mídia ou código operacional importado. Nenhuma afirmação de backup completo ou autorização de apagar discos decorre deste material.
