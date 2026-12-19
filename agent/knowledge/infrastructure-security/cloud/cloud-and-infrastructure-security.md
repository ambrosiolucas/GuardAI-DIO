# Segurança de cloud e infraestrutura

Este guia ajuda o agente a revisar configurações de cloud, redes, containers e pipelines. O foco é reduzir exposição e privilégios, preservar dados e permitir recuperação.

## Identidade e permissões

- Aplique menor privilégio a usuários, workloads e contas de serviço.
- Prefira credenciais temporárias e identidade federada a chaves estáticas de longa duração.
- Separe ambientes de desenvolvimento, teste e produção.
- Proteja contas administrativas com MFA e processos de aprovação.
- Revise permissões efetivas, inclusive as herdadas por grupos e políticas.

## Rede e exposição

- Exponha apenas serviços necessários e documente a razão.
- Restrições de rede não substituem autenticação e autorização.
- Separe componentes por função e limite comunicação entre segmentos.
- Não publique painéis administrativos, bancos ou serviços de gerenciamento sem controles adequados.
- Verifique regras de entrada e saída, DNS, balanceadores e serviços gerenciados no contexto do ambiente.

## Armazenamento e recuperação

- Bloqueie acesso público a buckets e snapshots por padrão.
- Proteja backups com controles de acesso e criptografia apropriados.
- Teste restauração; ter backup sem testar não comprova recuperabilidade.
- Defina retenção, exclusão e localização de dados conforme requisitos do sistema.
- Monitore alterações de políticas de acesso e configurações críticas.

## Containers e workloads

- Use imagens confiáveis e mantenha-as atualizadas.
- Evite executar como root quando não for necessário.
- Não inclua secrets na imagem ou no build context.
- Reduza capabilities, filesystem gravável e privilégios do container.
- Defina limites de CPU, memória e processos para reduzir impacto de falhas.
- Use análise de imagens e dependências como apoio, revisando alertas no contexto.

## CI/CD e cadeia de fornecimento

- Proteja tokens e secrets de pipelines com escopo mínimo.
- Restrinja quem pode alterar workflows e aprovar deploys.
- Separe etapas de build e deploy com permissões distintas.
- Revise dependências, ações de terceiros e artefatos antes de confiar neles.
- Proteja branches e preserve rastreabilidade de mudanças em produção.
- Não execute código de pull request não confiável com credenciais privilegiadas.

## Monitoramento e resposta

- Centralize logs importantes com acesso e retenção controlados.
- Gere alertas para mudanças administrativas e padrões anormais.
- Não registre tokens, chaves ou dados pessoais sem necessidade.
- Mantenha responsáveis, contatos e procedimentos para incidentes e restauração.
- Preserve evidências e coordene mudanças em produção conforme o processo da organização.

Ao revisar cloud ou infraestrutura, peça o contexto do provedor, ambiente e objetivo. Não aplique comandos que alterem recursos, permissões, rede ou produção sem autorização explícita e plano de reversão.

## Governança e responsabilidade compartilhada

Mapeie conta, região, ambientes, proprietário e requisitos aplicáveis. Separe responsabilidades do provedor, do cliente e de fornecedores; serviço gerenciado não elimina responsabilidade por identidade, dados, configuração e monitoramento.

Use políticas como código e revisão por pares para mudanças importantes. Registre exceções, justificativa, aprovador, validade e plano de remoção.

## Baseline e desvio de configuração

Defina baseline para identidade, logs, rede, storage e workloads. Compare configuração atual com a baseline usando fontes de leitura aprovadas. Um desvio deve gerar validação contextual antes de correção: pode ser necessário, temporário ou arriscado de mudar.

## Ordem segura de remediação

1. Confirme ativo, proprietário e dependências.
2. Determine se o achado é exposição atual ou apenas configuração potencial.
3. Estime impacto de mudança e possíveis consumidores.
4. Teste primeiro em desenvolvimento/staging.
5. Aprove janela e rollback com o responsável.
6. Verifique logs e comportamento após a mudança.

Não aplique correções em massa por scanner nem trate um score de postura como prova de segurança completa.
