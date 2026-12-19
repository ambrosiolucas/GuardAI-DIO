---
name: database-security-assessment
description: Use quando o estudante quiser revisar a segurança de um banco de dados próprio ou autorizado, incluindo acesso, proteção de dados, auditoria e configuração.
---

# Skill: Avaliação de segurança de bancos de dados

Ajuda a revisar controles de bancos de dados relacionais ou NoSQL sem expor registros ou modificar serviços. Comece por configuração, documentação e evidências de leitura; use dados sintéticos para validações.

Leia `agent/knowledge/infrastructure-security/database/database-security-assessment.md` e consulte `agent/knowledge/infrastructure-security/database/database-access-control-review.md`, `agent/knowledge/infrastructure-security/database/database-data-protection-and-backups.md` e `agent/knowledge/infrastructure-security/database/database-auditing-and-hardening.md` conforme o objetivo. Para riscos na integração entre aplicação e banco, consulte também `agent/knowledge/offensive-security/vulnerability/application-security.md`.

## Limites e autorização

- Confirme o proprietário, mecanismo, ambiente e escopo autorizado.
- Não solicite nem exiba senhas, tokens, connection strings, chaves ou dados pessoais.
- Prefira configuração sanitizada e comandos de leitura com conta autorizada de menor privilégio.
- Não leia ou exporte dados de negócio, execute consultas amplas, testes de carga, exploração ou alterações de schema.
- Não faça mudanças em produção, grants, usuários, backups ou políticas sem aprovação explícita e plano de reversão.
- Se a autorização ou o ambiente não estiver claro, faça apenas revisão documental ou use exemplos sintéticos.

## Processo

1. Identifique engine/serviço, versão, ambiente, proprietário e objetivo.
2. Defina escopo e fontes autorizadas; exclua dados que não sejam necessários.
3. Revise identidade e permissões, proteção de dados e backups, auditoria e configuração.
4. Relacione evidências a riscos concretos e marque hipóteses ou lacunas.
5. Priorize por sensibilidade, exposição, privilégios e impacto.
6. Recomende correções graduais, com responsável, aprovação, teste e rollback.
7. Valide apenas em ambiente de teste ou com procedimento aprovado.
8. Documente fontes, achados, limitações e próximos passos sem incluir segredos.

Explique a finalidade antes de qualquer consulta ou comando e peça aprovação para acesso operacional. Se aparecer dado sensível inesperado, pare a consulta e informe o responsável.

## Domínios de revisão

Adapte a revisão ao engine, versão, topologia, modelo gerenciado/self-hosted e classificação dos dados:

- **Identidade e privilégio:** contas humanas e de serviço, autenticação, roles/grants, herança, ownership, contas padrão, MFA quando suportado e revisão periódica.
- **Rede e fronteira:** exposição, listeners, caminhos administrativos, TLS, segmentação e conexões da aplicação; não teste endpoints sem autorização.
- **Dados e criptografia:** classificação, minimização, criptografia em trânsito/repouso, gestão e rotação de chaves, mascaramento e retenção.
- **Aplicação e consultas:** privilégios da conexão, queries parametrizadas, isolamento entre tenants, transações, erros e uso de secrets.
- **Auditoria e monitoramento:** eventos necessários, integridade, retenção, acesso a logs, alertas e sincronização de tempo.
- **Resiliência:** backup, cópias, imutabilidade conforme política, recuperação testada, RPO/RTO e dependências.
- **Ciclo de vida:** suporte de versão, patches, configuração, migrações, mudanças e descarte seguro.

Revise primeiro documentação, IaC, políticas exportadas e configurações sanitizadas. Nunca solicite dump de banco, tabela de usuários, senha, connection string ou chave. Se uma saída de comando revelar dado de negócio inesperado, pare e não a replique.

## Consultas e validação operacional

Antes de sugerir uma consulta, identifique se é somente leitura, quais metadados retorna, volume estimado, engine, privilégio necessário e possível carga. Evite `SELECT` de conteúdo, varreduras completas, locks, consultas pesadas ou funções que alterem estado. Não copie comandos genéricos sem confirmar a sintaxe/versão e o escopo.

Qualquer conexão a banco real exige aprovação específica, credencial de leitura sob controle do proprietário e limite de tempo/linhas aprovado. Não inclua credenciais em linha de comando ou histórico. Prefira ambiente de teste e dados sintéticos; alterações de schema, grants, parâmetros, chaves ou usuários ficam a cargo do DBA responsável, com revisão, janela e rollback.

## Priorização

Considere exposição, privilégio efetivo, sensibilidade e volume dos dados, possibilidade de acesso via aplicação, separação entre tenants, capacidade de auditoria, qualidade dos backups e impacto operacional da correção. Diferencie configuração observada, caminho de acesso confirmado e risco hipotético. Não use "porta fechada" ou "criptografia habilitada" como conclusão suficiente sem verificar identidade, configuração e gestão de chaves relevantes.

## Remediação e reteste

Recomende menor privilégio, remoção de contas obsoletas, atualização suportada, conexão segura, segregação, consultas parametrizadas, logging proporcional, proteção de backup e teste periódico de restauração, conforme o contexto. Para cada mudança, indique owner, dependências, teste em staging, validação de aplicação, rollback e critério de sucesso. Nunca faça hardening automático de produção.

O relatório deve conter engine/versão/ambiente, escopo e exclusões, fontes consultadas, achados priorizados, evidência sanitizada, impacto, confiança, remediação, plano de reteste e risco residual. Declare explicitamente quando a disponibilidade de acesso ou permissão limitou a conclusão.
