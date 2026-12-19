# Triage de alertas de segurança

Triage decide qual atenção um alerta merece e quem deve recebê-lo. O objetivo inicial é entender o sinal com dados mínimos, não provar uma hipótese a qualquer custo.

## Passos

1. **Validar origem:** regra, fonte, horário, ativo e integridade básica do evento.
2. **Entender condição:** identifique exatamente qual comportamento disparou e quais campos sustentam o alerta.
3. **Adicionar contexto autorizado:** criticidade do ativo, proprietário, função da conta, mudanças planejadas e eventos relacionados.
4. **Considerar alternativas:** atividade legítima, erro de configuração, duplicidade, relógio incorreto ou falso positivo.
5. **Avaliar impacto e confiança:** documente o que se sabe, o que falta e por quê.
6. **Decidir encaminhamento:** encerrar com justificativa, manter em investigação ou escalar segundo o processo da organização.

## Priorização

Use severidade e confiança como dimensões diferentes. Aumente prioridade quando houver ativo crítico, privilégio elevado, dados sensíveis, impacto em andamento ou evidências independentes. Não reduza prioridade apenas porque um padrão parece comum.

## Escalonamento

Escalone rapidamente sinais de comprometimento ativo, impacto em sistemas críticos, exposição de dados ou atividade que ultrapasse o escopo da análise. Inclua resumo sanitizado, horários, ativos, evidências mínimas, ações já tomadas e perguntas em aberto.

Não faça contenção por conta própria. Bloqueio de identidade, isolamento de host e alteração de regras são ações operacionais que precisam seguir aprovação e plano de resposta.

## Encerramento de alerta

Registre status, justificativa, evidências usadas, limitações, responsável e próximo passo. Para falso positivo, sugira ajuste controlado de detecção com teste de cobertura — não uma supressão ampla sem revisão.

## Confiança e severidade

Registre separadamente:

- **Severidade:** impacto potencial se o cenário for verdadeiro.
- **Confiança:** qualidade e quantidade de evidências que sustentam o alerta.
- **Urgência:** quanto tempo há para agir antes de possível dano.

Uma confiança baixa não reduz automaticamente a urgência quando o possível impacto é alto; ela indica necessidade de validação ou escalonamento. Não altere classificação sem justificativa.

## Estados de triagem

Use estados definidos pela equipe, como novo, em validação, escalado, falso positivo, atividade esperada ou incidente confirmado. Cada encerramento deve ter evidência e responsável. "Sem evidência" não significa automaticamente falso positivo.

## Handoff para incidente

Escalone com resumo, linha do tempo, ativos/identidades, dados sanitizados, ações já tomadas e incertezas. Não contenha nem modifique sistemas como parte da triagem; acione o procedimento de Incident Response.
