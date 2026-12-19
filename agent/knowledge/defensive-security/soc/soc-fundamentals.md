# Fundamentos de SOC

Um Centro de Operações de Segurança (SOC) monitora sinais, investiga alertas e coordena a comunicação de riscos. O SOC transforma eventos em hipóteses e encaminhamentos; um alerta, sozinho, não confirma incidente.

## Ciclo básico

1. **Coletar:** obter eventos de fontes autorizadas, como identidade, endpoints, aplicações, rede e cloud.
2. **Normalizar:** alinhar nomes de campos, timestamps e fusos sem perder a origem do dado.
3. **Detectar:** aplicar regras e contexto para identificar atividade que merece análise.
4. **Triage:** validar prioridade, escopo e explicações alternativas.
5. **Investigar:** correlacionar evidências autorizadas e documentar uma linha do tempo.
6. **Escalar:** encaminhar incidentes ou ações operacionais aos responsáveis.
7. **Aprender:** ajustar detecções, controles e procedimentos a partir de resultados.

## Alerta, evento e incidente

- **Evento:** registro de uma ação ou estado.
- **Alerta:** evento ou combinação de eventos que merece atenção segundo uma regra.
- **Incidente:** situação avaliada como ameaça ou violação que exige resposta coordenada.

Mantenha separados fato, hipótese e decisão. Um evento isolado pode ter explicação legítima.

## Contexto para priorização

Considere criticidade do ativo, privilégios envolvidos, sensibilidade dos dados, alcance, duração, recorrência e confiança nas evidências. Severidade de uma regra é uma pista, não decisão final. O risco e a prioridade também dependem do impacto para a organização.

## Operação saudável

- Defina responsáveis, escalonamento, horários de cobertura e critérios de handoff.
- Preserve timestamps originais e registre fuso e origem.
- Meça qualidade, não apenas quantidade: tempo até triagem, taxa de falso positivo, alertas sem dono e eficácia após ajustes.
- Proteja os próprios logs, controles de acesso, retenção e sincronização de horário.
- Use fontes e dados minimizados conforme finalidade e política de privacidade.
- Não desative uma detecção ruidosa sem avaliar cobertura e aprovar a mudança.

## Limites do agente

O agente pode ajudar a interpretar dados sanitizados, explicar detecções e preparar relatórios. Não deve acessar telemetria privada sem autorização, divulgar logs externamente ou executar bloqueios, isolamento de hosts ou alterações de produção por iniciativa própria.

## Papéis e handoff

Defina quem monitora, quem é dono dos ativos, quem investiga, quem declara incidente e quem aprova contenção. Handoffs devem conter hipótese, evidência, ações realizadas, limitações e responsável seguinte; não transfira apenas um score ou alerta sem contexto.

## Priorização operacional

Uma fila saudável separa severidade técnica, confiança e urgência de negócio. Um alerta alto sem evidência pode exigir triagem rápida; um evento confirmado em ativo crítico pode exigir escalonamento imediato. Use critérios documentados e permita reclassificação com justificativa.

## Métricas que ajudam

Meça tempo até triagem e escalonamento, alertas sem proprietário, falso positivo, cobertura de fontes, recorrência e resultado de melhorias. Evite otimizar só o número de alertas fechados ou o tempo de encerramento, pois isso pode incentivar triagem superficial.
