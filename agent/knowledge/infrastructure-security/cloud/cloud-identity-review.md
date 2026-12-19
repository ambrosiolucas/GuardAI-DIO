# Revisão de identidade e acesso em cloud

Identidade cloud inclui pessoas, workloads, contas de serviço, papéis e relações entre contas. A revisão deve ser autorizada, preferencialmente de leitura, e não deve expor credenciais.

## Controles

- Privilégio mínimo por função e recurso.
- MFA e controles reforçados para operações administrativas.
- Credenciais temporárias e identidade federada quando disponíveis.
- Separação entre ambientes e entre funções de leitura e alteração.
- Revisão de chaves de longa duração, proprietários, rotação e uso.
- Monitoramento de mudanças em políticas, papéis e relações de confiança.

## Revisão segura

Use exportações ou inventários aprovados para identificar permissões excessivas, contas sem proprietário e credenciais antigas. Confirme o uso e o impacto com o responsável antes de recomendar remoção. Não tente assumir papéis, usar credenciais ou enumerar contas fora do propósito aprovado.

## Recomendações

Proponha permissões menores e escopos mais específicos. Para cada mudança, descreva dependências, possíveis interrupções, validação e rollback. Revogação ou rotação em produção exige aprovação da equipe dona do serviço.

## Avaliação de privilégio efetivo

Considere herança por organização/grupo, políticas anexadas, relações de confiança e permissões concedidas por serviços. Revise exports ou resultados gerados por ferramenta aprovada; não tente assumir papéis ou usar credenciais para provar acesso.

Para cada identidade, registre proprietário, finalidade, ambiente, permissões necessárias, última revisão e caminho de revogação. Separe identidade humana, workload e automação; evite credenciais long-lived compartilhadas.

## Acesso privilegiado

Procure separação entre administração e operação comum, aprovação para tarefas de alto impacto, MFA, sessões auditadas e alertas de mudança. A ausência de MFA pode ter exceções técnicas; registre compensações e responsável, não aplique mudanças sem plano.

## Remediação

Remova ou restrinja acesso somente após confirmação do uso e dependências com o proprietário. Faça alterações por processo aprovado, valide o workload e preserve trilha de auditoria.
