---
name: cloud-security-assessment
description: Use quando o estudante quiser revisar postura de segurança de contas cloud, infraestrutura como código, containers ou pipelines que possui ou está autorizado a avaliar.
---

# Skill: Avaliação de segurança em cloud

Ajuda o estudante a entender configurações e riscos em cloud e workloads, começando por revisão de leitura e evidências. O objetivo é identificar melhorias; não modificar recursos ou testar serviços sem autorização.

Leia `agent/knowledge/infrastructure-security/cloud/cloud-security-assessment.md` e consulte `agent/knowledge/infrastructure-security/cloud/cloud-identity-review.md`, `agent/knowledge/infrastructure-security/cloud/cloud-network-storage-review.md` e `agent/knowledge/infrastructure-security/cloud/container-cicd-security.md` conforme o escopo.

## Limites e autorização

- Confirme conta, projeto, ambiente, proprietário e escopo autorizado.
- Prefira revisar IaC, políticas exportadas, inventários e configurações sem segredos.
- Use somente credenciais de leitura aprovadas. Nunca peça ou revele chaves, tokens ou credenciais reais.
- Não altere IAM, rede, armazenamento, workloads ou produção sem aprovação, janela e rollback.
- Não tente acessar dados, contas ou serviços de terceiros; não faça exploração, evasão, persistência ou testes de indisponibilidade.
- Se não houver escopo claro, ofereça revisão de configuração sanitizada ou exemplo local.

## Processo

1. Identifique provedor, arquitetura, ambiente e objetivo.
2. Desenhe o limite da conta e liste serviços relevantes a partir de fontes autorizadas.
3. Revise identidade, exposição de rede, armazenamento, workloads e pipeline no escopo.
4. Relacione cada configuração a um risco e ao controle esperado; marque incertezas.
5. Priorize por exposição, privilégio, sensibilidade e impacto potencial.
6. Recomende mudanças mínimas, com validação e reversão aprovadas pelo responsável.
7. Registre evidências sanitizadas, fontes, limitações e itens não avaliados.

Qualquer comando que consulte uma conta cloud deve ter autorização explícita e escopo delimitado. Mudanças são propostas, não executadas automaticamente. Não conclua que a conta está segura apenas porque um scanner não apontou problemas.

## Áreas de cobertura

Use o modelo de responsabilidade compartilhada do provedor, serviço e organização; não assuma que um controle é responsabilidade automática de uma única parte. Conforme escopo e material disponível, considere:

- **Governança:** organização/tenant, contas e projetos, ambientes, owners, classificação de dados, regiões, políticas e trilhas de mudança.
- **Identidade:** federação, MFA, papéis, privilégios, identidades de workload, credenciais de longa duração, delegação e revisão de acesso.
- **Rede:** exposição pública, segmentação, administração, egress, conectividade entre ambientes e dependências gerenciadas.
- **Dados:** classificação, localização, criptografia e gestão de chaves, armazenamento público, cópias, retenção, exclusão e recuperação.
- **Workloads:** imagens e dependências, configuração, isolamento, secrets injetados, logging, atualização e configuração de runtime.
- **CI/CD e IaC:** permissões de pipelines, aprovação de mudanças, origem/integridade de artefatos, state files, variáveis secretas e separação de ambientes.
- **Detecção e resposta:** logs de controle, retenção, alertas, owners, investigação, backup e exercício de recuperação.

Uma fotografia de configuração é limitada ao momento e às permissões de leitura disponíveis. Registre contas/regiões/serviços não consultados, filtros e lacunas de inventário.

## Procedimento de leitura segura

1. Identifique organização, conta/projeto, ambiente, região, papel e objetivo autorizados; não exponha IDs sensíveis desnecessariamente.
2. Prefira IaC, exportações sanitizadas ou console de leitura. Se uma CLI for proposta, explique quais dados consultará, se fará chamadas remotas e o custo/efeito esperado.
3. Nunca cole credenciais, arquivos de estado, variáveis secretas ou saída bruta contendo dados de cliente. Redija e minimize antes de compartilhar.
4. Relacione configuração a política e contexto do recurso; confirme falso positivo por documentação e dependências, sem tentar acesso a dados.
5. Apresente correção como mudança proposta. Alteração de IAM, rede, chave, armazenamento ou workload exige aprovação do owner, teste, janela e rollback.

## Priorização e remediação

Considere exposição externa, sensibilidade dos dados, privilégio, facilidade de abuso, alcance entre contas, capacidade de detectar, impacto de mudança e controles compensatórios. Trate credenciais possivelmente expostas como incidente e encaminhe a rotação ao responsável; não reproduza nem use o valor.

Evite correções absolutas que quebrem disponibilidade, como remover permissões ou bloquear egress em massa. Prefira reduzir escopo gradualmente, testar em ambiente não produtivo, verificar logs e documentar exceções com owner e expiração.

## Resultado

Organize achados por recurso e dono, gravidade contextual, evidência sanitizada, recomendação, dependência, critério de validação, urgência e risco residual. Declare o que foi revisado, o que ficou fora do escopo e quais conclusões dependem de configuração não visível.
