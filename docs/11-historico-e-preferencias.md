# 11 — Histórico resumido e preferências

[Índice](../README.md)

Síntese da conversa disponível e dos registros locais relacionados, revisados para publicação. Não é transcrição integral, auditoria de todas as conversas da conta ou prova independente dos eventos. Dados privados e identificadores foram omitidos.

## Evolução técnica

| Data de referência em 2026 | Descoberta / decisão |
|---|---|
| 24/08 | Controles ACPI lógicos não bastaram; WFOV produziu rotação real das duas fans e confirmação humana |
| 24/08 | Curva inicial medida; firmware sobrescrevia override; controle próprio ganhou duração limitada |
| 24–27/08 | Transições Integrated produziram deadlocks; Hybrid mantido como baseline e testes alternativos separados |
| Agosto | GPE6F estudado separadamente do EC principal; mitigação de interrupção tratada fora do controle físico das fans |
| Agosto | Ensaio s2idle/LTS falhou com PCIe/Wi-Fi/SD e tarefas D; sono deixou de ser presumido seguro |
| 27/09 | Revisão de sensores, estados e evidência; TCC efetivo de 92 °C registrado |
| 28/09 | Corrigido reaproveitamento de idade GPU após suspensão/ausência |
| 02–08/10 | Leitura assíncrona e tratamento da primeira aquisição GPU; espera legítima não deveria virar falha persistente |
| 10/10 | Investigada corrida de ACL NVIDIA no boot; dispositivo disponível fora do serviço não significava acesso dentro dele |
| Outubro | Transporte/hibernação tratado como experimento; tampa fechada não demonstrou sono |
| 16/11 | CPU fria com clocks muito baixos e PROCHOT externo; recuperar fan não resolveu necessariamente a limitação |
| 25/11 | Preparado kit de migração limpa e ensaios funcionais em VM; não houve atestação de host limpo |
| 26/11 | 4.2.1 reduziu resposta a picos; tendência ainda elevava Silencioso; 4.2.2 corrigiu esse caminho |
| 26/11 | Backup também coincidiu com calor real sustentado; silêncio não justificava enfraquecer proteção |
| 30/11 | Revisão de fontes, documentação e estado; decisão de publicar conhecimento para reconstrução independente |

As permissões históricas sobre discos e testes mudaram ao longo do tempo. O novo agente deve consultar a decisão atual do proprietário; datas antigas não são uma autorização operacional permanente.

## Comportamento desejado pelo proprietário

- Agir com autonomia no trabalho autorizado e investigar com evidência quando a causa estiver incerta.
- Silêncio e pouca oscilação em uso normal, sem sacrificar proteção contra calor sustentado ou falhas reais.
- Explicar por que as fans subiram e diferenciar preferência escolhida de proteção efetiva.
- Controle cotidiano sem senha repetida, sem senha armazenada e sem ampliar autorização administrativa além do necessário.
- Preservar aplicações em andamento quando a solicitação for apenas investigar; não interromper jobs por hipótese.
- Diagnóstico temporário deve terminar; não acumular monitores, timers ou consultas de GPU adicionais.
- Validação no notebook e percepção acústica são diferentes de aprovação de testes automatizados.
- Fontes limpas/revisadas e reinstalação independente, preservando conhecimento sem transportar confiança cega do sistema anterior.
- Liberdade total de desenho para o novo agente; o controlador antigo não precisa ser reproduzido.

## Síntese de armazenamento relevante ao novo agente

O proprietário quer reutilizar um SSD que estava sob recuperação protegida. A preservação passou por armazenamento externo e nuvem, com limitações de cobertura. Instalação/limpeza não foi realizada por este repositório. Antes de descartar a origem ou o SSD antigo, resolver as dependências do [documento 10](10-migracao-e-preservacao.md).
