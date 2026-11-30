# 10 — Instalação limpa, dados e dependências

[Índice](../README.md)

## Decisão do proprietário

A intenção é instalar Omarchy do zero em outro SSD e reconstruir as personalizações, partindo da hipótese de que o sistema anterior possa ter sido comprometido em nível root. O desejo de recuperar personalizações não equivale a confiar nos executáveis anteriores.

Um repositório privado ou público não garante que seu código seja seguro. Assinatura de commit demonstra uma propriedade de autoria/verificação, não uma auditoria de comportamento. Fontes e versões precisam de revisão compatível com seu privilégio.

A mídia oficial deve ser obtida/verificada a partir de ambiente confiável. Ensaios de instalação em VM no host anterior serviram como validação funcional limitada, não como prova independente de integridade do host ou da mídia. Consulte a documentação oficial atual do Omarchy, evitando instruções antigas de outra versão.

## Dependência importante antes de descartar o SSD antigo

No histórico deste caso, uma preservação de dados foi distribuída entre um repositório no SSD antigo e outro em SSD USB. O USB isolado não era automaticamente uma cópia integral autossuficiente. O envio à nuvem também não foi demonstrado completo para esse conjunto.

Existiram conferências de hashes e restauração de amostras sem consultar o disco de origem. Isso não equivale a abrir todos os arquivos e, por ter ocorrido no host sob suspeita, precisa de confirmação independente antes de destruir a única fonte.

O SSD USB de backup não deve ser confundido com o alvo de instalação. Nomes como nvme0n1/sda são voláteis; identidade e papel de cada mídia precisam ser conferidos na sessão atual. Esta publicação não inclui seriais, chaves de backup, caminhos de dados pessoais ou autorização de apagamento.

## Nuvem não é sinônimo de cobertura completa

O inventário anterior encontrou exclusões e capturas congeladas que não continham mudanças posteriores. Entre os itens que exigiam verificação separada:

- repositórios de preservação guardados dentro de diretórios excluídos do backup;
- outros discos/partições e pastas remotas montadas;
- imagens e dados de máquinas virtuais, com fluxo próprio;
- volumes/bancos de containers, que podem conter dados únicos;
- lixeiras, arquivos omitidos e material alterado depois do snapshot;
- chaves históricas necessárias para decifrar backups, distintas das novas credenciais operacionais.

Um serviço ativo, mount funcionando, objeto remoto ou status antigo não comprova restauração. Falhas Restic de lock foram registradas; não remover locks ativos ou iniciar cópias concorrentes só para obter uma mensagem de sucesso.

## Reconstrução das personalizações

O kit anterior continha inventários e referências; algumas entradas eram apenas referências/hashes, sem cópia real do arquivo. Não presumir que todo o controlador está em GitHub ou no kit.

Use fontes privadas antigas como material para revisão, não como bootstrap automaticamente confiável. Evitar restauração em bloco de raiz/home, hooks, autostart, configurações de sistema, credenciais e binários. Opções noexec, sozinhas, não impedem que um interpretador execute um script lido do disco antigo.

Novos acessos devem ser estabelecidos por ambiente confiável, com identidades próprias e privilégio mínimo. Rotação de acessos potencialmente expostos não deve destruir a única chave que ainda permite ler um backup histórico. Este repositório não contém nem solicita esses valores.

## Outros cuidados do Omarchy

Preferir extensões/configurações do usuário e a integração oficial da versão instalada, mantendo fontes de pacotes separadas de customizações. O histórico exigia preservar recuperação de boot, validar o efeito real no desktop e registrar rollback.

Atualização de pacote, primeiro boot, teste de VM e aceitação física são marcos distintos. Evitar misturar recuperação de armazenamento, troca de modo GPU e ensaios térmicos numa única intervenção que torne a causa de uma falha impossível de localizar.
