# Validação de detecções Purple Team

Esta validação mede se uma atividade segura e aprovada produz os sinais defensivos esperados. Use eventos sintéticos sempre que possível.

## Métricas

- O evento chegou à fonte de telemetria?
- Os campos e timestamps são suficientes para investigação?
- A regra gerou alerta no prazo esperado?
- O alerta contém contexto útil e severidade coerente?
- O fluxo de triagem encaminhou ao responsável correto?
- Houve falso positivo ou lacuna de cobertura?

## Método

Defina critério esperado antes do teste. Execute uma única simulação aprovada, compare com logs e alerta sanitizados e registre atraso, campos ausentes e limitações. Não adicione ações para contornar ou evitar a detecção.

## Ajustes

Recomende mudança em modo de teste ou staging, inclua casos positivos e negativos e solicite revisão por responsáveis antes de produção. Preserve cobertura de outras detecções e registre versão, aprovador e plano de reversão.

## Instrumentação e sincronização

Confirme que fontes e relógios estão funcionais antes do exercício. Registre horário/fuso da simulação e IDs de correlação. Uma detecção ausente pode ser falha de ingestão, parsing, regra, alerta ou encaminhamento; separe essas etapas antes de propor solução.

## Critérios de aprovação

Defina previamente prazo, campos mínimos, proprietário do alerta e ação esperada. Registre resultado como passou, falhou ou inconclusivo com evidência. Não considere "não alertou" suficiente para concluir que uma técnica passou despercebida sem confirmar cobertura da fonte.

## Segurança dos dados

Use eventos e identidades sintéticas. Masque dados internos desnecessários e não envie telemetria para fornecedores externos sem aprovação. Mantenha alertas e logs de teste segundo a retenção acordada.
