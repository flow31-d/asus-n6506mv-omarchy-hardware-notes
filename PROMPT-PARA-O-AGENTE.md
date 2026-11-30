# Texto para entregar ao agente do Omarchy novo

Quero reconstruir do zero o controle térmico do meu ASUS Vivobook Pro 15 N6506MV e integrar corretamente sua NVIDIA RTX 4060 Laptop ao Omarchy recém-instalado.

Você tem liberdade para escolher o desenho do sistema, ferramentas, algoritmos, interface e forma de empacotamento. Este repositório oferece conhecimento prévio do hardware, falhas reproduzidas e preferências do proprietário. Você pode substituir as escolhas anteriores quando houver fundamento e validação.

O sistema anterior deve ser tratado como potencialmente comprometido em nível root. Use este material como referência textual; reconfirme identidade, firmware, topologia, interfaces e limites a partir da instalação confiável. Não há comprovação aqui de infecção nem garantia de ausência dela. Fontes privadas eventualmente fornecidas depois precisam de revisão antes de execução.

Minhas prioridades:

- Duas ventoinhas realmente funcionando, com telemetria válida e recuperação honesta quando algo falhar.
- Comportamento silencioso e estável no uso normal. Picos breves não devem provocar acelerações desnecessárias; calor sustentado, emergência e falha real continuam exigindo proteção.
- NVIDIA utilizável quando necessária e economia quando ociosa, sem o próprio monitoramento mantê-la acordada desnecessariamente.
- Respeitar as saídas de vídeo e as diferenças entre modo de GPU, Runtime PM e suspensão do notebook.
- Controle cotidiano sem repetir senha administrativa a cada troca de modo, com privilégios limitados e sem guardar senha.
- Estado compreensível: modo solicitado, comportamento efetivo, motivo da decisão, temperaturas, idade das leituras e RPM reais das duas fans.
- Pouca sobrecarga, sem acumular monitores temporários ou consultas GPU presas.

Comece pelo README, depois pelos documentos 01, 02, 03, 04 e 06. O documento 09 separa o que já foi observado do que continua aberto. O documento 10 registra cuidados de migração e dependências que não podem ser perdidas.

Alguns fatos que poupam muita tentativa: `WFOV` movimentou fisicamente as fans; os cinco objetos ACPI de fan não são cinco fans físicas; havia sobrescrita do override pelo firmware; uma falha de ACL no boot já produziu falsa ausência de temperatura NVIDIA; o código antigo exigia o Kingston pelo serial; foi medido TCC efetivo de 92 °C; o retorno autônomo ao firmware sob carga prolongada não está comprovado.

Ao avaliar uma hipótese, diferencie dados novos do hardware, relatos históricos, escolhas de software e resultados simulados. Não conclua funcionamento somente por serviço ativo, comando aceito, testes automatizados ou um único boot. Identifique resultados físicos e limites de validação sem transformar incerteza em sucesso.

Este pedido de reconstrução não transfere automaticamente permissões históricas para apagar mídias, alterar outros hosts ou reutilizar credenciais. O alcance dessas operações depende da autorização atual do proprietário.
