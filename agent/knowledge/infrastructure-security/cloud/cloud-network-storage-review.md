# Revisão de rede e armazenamento cloud

Uma revisão de rede e armazenamento verifica exposição, segmentação e proteção dos dados em recursos dentro do escopo autorizado.

## Rede

- Confirme quais serviços precisam ser públicos e por quê.
- Revise regras de entrada e saída, caminhos administrativos e separação de ambientes.
- Identifique dependências entre redes e serviços sem testar conexões não autorizadas.
- Verifique logs de auditoria e alertas de mudanças relevantes.

## Armazenamento

- Revise políticas de acesso público, compartilhamento e permissões herdadas.
- Considere criptografia, classificação, retenção e descarte.
- Confirme proteção e testes de restauração de backups.
- Evite copiar conteúdo de buckets ou volumes para provar exposição; valide por configuração e metadados autorizados.

## Correções

Bloqueio de acesso público ou mudança de rede pode interromper sistemas legítimos. Identifique proprietário, consumidores e dependências; proponha teste e reversão. Não aplique alterações sem aprovação e janela combinada.

## Caminho de acesso aos dados

Desenhe identidade, serviço intermediário, política de rede, recurso de armazenamento e consumidores. Revise ACLs, políticas, links temporários e permissões herdadas usando metadados autorizados. Não abra ou baixe objetos para demonstrar exposição.

## Backups e cópias

Inclua snapshots, réplicas, exportações e ambientes de recuperação. Verifique identidade que pode ler/apagar, proteção contra alteração, retenção e teste de restauração. Cópias podem conter dados mais permissivos ou antigos que o sistema principal.

## Exposição externa

Confirme acesso público por política e configuração oficial, sem requisitar conteúdo. Revise DNS, balanceadores e regras de rede no escopo. Se encontrar possível exposição, documente o mínimo, avise o dono e não tente acessar dados.
