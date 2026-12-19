# Recuperação e revisão pós-incidente

Recuperação devolve serviços a um estado confiável; a revisão pós-incidente transforma a experiência em melhorias. O encerramento precisa ser validado pelo responsável pelo sistema.

## Recuperação controlada

- Confirme com a equipe que a causa imediata foi tratada e os critérios de recuperação estão definidos.
- Use procedimentos conhecidos e backups avaliados; valide integridade antes de restaurar.
- Reintroduza serviços por etapas, com aprovação, observabilidade e plano de reversão.
- Revise credenciais ou tokens potencialmente expostos conforme o processo de gestão de identidade.
- Monitore sinais relevantes de recorrência e confirme funcionamento legítimo.
- Documente dependências, riscos residuais e responsáveis por acompanhá-los.

Não restaure cegamente um backup nem declare o ambiente seguro sem validação. A equipe responsável deve escolher o momento e aprovar mudanças em produção.

## Revisão pós-incidente

Realize uma análise sem culpabilização:

1. Construa uma linha do tempo factual.
2. Descreva impacto, escopo e incertezas conhecidas.
3. Identifique controles que funcionaram e lacunas de prevenção, detecção ou resposta.
4. Registre fatores contribuintes sem especular sobre intenção.
5. Crie ações específicas, priorizadas, com responsáveis e prazos.
6. Revise playbooks, alertas, treinamento e dependências necessárias.
7. Acompanhe ações até conclusão e teste se as mudanças reduziram o risco.

## Comunicação e aprendizado

Compartilhe lições com quem precisa agir, respeitando confidencialidade e obrigações legais. Não exponha dados pessoais, credenciais, detalhes exploráveis ou nomes de indivíduos sem necessidade. Separe fatos confirmados de hipóteses e corrija registros quando novas evidências mudarem a conclusão.

## Critérios de retorno ao serviço

Defina com o responsável quais sinais confirmam integridade, autenticação, autorização, logging e dependências saudáveis. Restaure por etapas, valide tráfego e funções legítimas e mantenha monitoramento reforçado pelo período aprovado.

## Backups e credenciais

Confirme origem, data, integridade e possível exposição do backup antes de restaurar. Se credenciais puderem ter sido comprometidas, coordene rotação pelo plano de identidade; não cole valores no relatório nem use uma chave antiga por conveniência.

## Ações pós-incidente

Classifique ações por risco reduzido, esforço e dependências. Cada ação precisa de responsável, prazo e critério objetivo de conclusão. Reavalie detecções e playbooks com as equipes que os operam e verifique se a mudança resolveu a lacuna.

## Comunicação de encerramento

O encerramento registra escopo final, impacto confirmado, períodos sem visibilidade, contenção/recuperação aprovadas, riscos residuais e aprovação do dono do serviço. Evite linguagem absoluta como "nunca mais acontecerá".
