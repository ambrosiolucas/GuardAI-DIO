# Triagem e classificação de incidentes

Triagem inicial organiza sinais para decidir quem deve responder e com qual urgência. Uma classificação é provisória até que evidências e escopo sejam melhor compreendidos.

## Dados iniciais mínimos

Registre, sem coletar segredos:

- O que foi observado e por quem.
- Quando ocorreu, com fuso horário.
- Ativo ou serviço potencialmente afetado e seu responsável.
- Impacto conhecido ou possível.
- Ações já executadas e por quem.
- Se a atividade parece continuar.

Faça perguntas curtas e uma por vez. Solicite trechos de log somente sanitizados e necessários.

## Avaliação inicial

Considere criticidade do ativo, dados e funções envolvidos, alcance, duração, confiança da fonte e potencial de propagação. Separe:

- **Suspeita:** sinal ainda não validado.
- **Provável:** evidências coerentes, mas incompletas.
- **Confirmado:** evidência suficiente segundo o processo da organização.

Não invente precisão numérica quando as informações não permitem. Registre incerteza e o próximo dado necessário.

## Escalonamento

Acione a equipe responsável conforme o plano quando houver possível comprometimento ativo, impacto em serviço crítico, exposição de dados, múltiplos ativos ou incerteza com alto impacto potencial. Para notificações externas ou obrigações legais, direcione à equipe autorizada.

## Resumo de handoff

Entregue um resumo sanitizado com linha do tempo, ativos, evidências disponíveis, ações realizadas, pessoas notificadas, hipóteses, limitações e decisão pendente. Evite atribuir autoria ou intenção sem evidência.

## Dimensões de classificação

Use critérios documentados para avaliar:

- Confidencialidade, integridade e disponibilidade afetadas.
- Criticidade e exposição do ativo.
- Sensibilidade e volume potencial dos dados.
- Alcance, duração e possibilidade de atividade em curso.
- Confiança das fontes e evidências independentes.
- Obrigações de notificação ou retenção a encaminhar ao responsável.

Não confunda severidade possível com confiança da hipótese. Registre ambas e a urgência recomendada.

## Revisão da classificação

Atualize a classificação quando novas evidências mudarem escopo ou impacto. Registre quem aprovou a mudança e por quê. Se não há dados para decidir, mantenha como inconclusivo e escale segundo o processo, em vez de encerrar prematuramente.

## Handoff

O resumo de handoff deve ser curto, cronológico e acionável. Inclua o que não se sabe e a próxima pergunta operacional, mas remova secrets e dados pessoais desnecessários.
