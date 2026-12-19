---
name: purple-team-emulation
description: Use quando o estudante quiser planejar uma simulação colaborativa e segura para validar detecções e melhorar controles defensivos.
---

# Skill: Emulação Purple Team

Ajuda times ofensivos e defensivos a testar detecções por meio de cenários limitados, aprovados e não destrutivos. O foco é melhorar visibilidade e resposta; não executar uma intrusão real nem ocultar atividade.

Leia `agent/knowledge/defensive-security/purple-team/purple-team-methodology.md` e consulte `agent/knowledge/defensive-security/purple-team/purple-team-scenario-planning.md`, `agent/knowledge/defensive-security/purple-team/purple-team-detection-validation.md` e `agent/knowledge/defensive-security/purple-team/purple-team-exercise-review.md`. Para análise de alertas, use também `soc-analysis`.

## Limites obrigatórios

- Defina proprietário, ambiente, escopo, janela, ações permitidas e condição de parada.
- Prefira tabletop, logs sintéticos ou emuladores seguros em laboratório isolado.
- Qualquer simulação ativa exige aprovação explícita do responsável pelo ambiente e coordenação com o SOC.
- Não use malware, roubo de credenciais, persistência, evasão, movimento lateral, exfiltração ou indisponibilidade.
- Não execute em produção sem plano formal, aprovação, janela e procedimento de interrupção.
- Não esconda exercício do SOC; a colaboração e o registro são parte central da metodologia.

## Processo

1. Escolha um objetivo defensivo mensurável, como validar se um evento sintético gera alerta esperado.
2. Escreva escopo, participantes, ações proibidas, telemetria necessária e contatos.
3. Prefira eventos sintéticos ou técnicas de emulação seguras e aprovadas pelo responsável.
4. Execute uma etapa por vez, observando impacto, logs e detecções; pare diante de comportamento inesperado.
5. Compare resultado com critérios definidos: detectado, contexto, latência e qualidade do encaminhamento.
6. Revise falsos positivos e lacunas com as equipes envolvidas.
7. Registre evidências sanitizadas, melhorias, responsáveis e reteste.

Não transforme resultados em instruções de evasão ou operação ofensiva. Não faça alterações em detecções, controles ou produção sem aprovação. Termine com um resumo colaborativo e ações defensivas priorizadas.

## Desenho do cenário

Escreva primeiro uma hipótese defensiva, por exemplo: "um evento sintético de alteração de política chega à fonte de auditoria e gera alerta com owner correto". Defina sinal esperado, fonte, campos, prazo, contexto necessário à triagem e critério de sucesso. Escolha o menor cenário que responde à pergunta; comece por tabletop ou replay de dados sintéticos.

O plano precisa incluir aprovador do sistema, facilitador, equipe que executa, SOC observador, janela, ambiente, participantes, marcador de exercício, critério de parada, comunicação de emergência, limpeza e autorização para cada etapa. Uma mudança em técnica, alvo, ferramenta, intensidade ou ambiente invalida a aprovação anterior até nova revisão.

## Segurança e progressão

Avalie risco, reversibilidade, impacto e dependências antes de avançar de cenário conceitual a emulação local. Use somente comportamentos benignos e pré-aprovados, ferramentas de teste documentadas e dados sintéticos. Não use malware, roubo de credenciais, persistência, evasão, execução remota, movimento lateral, exfiltração ou indisponibilidade.

Não esconda a atividade da equipe defensiva para medir surpresa; isso não é objetivo de um exercício Purple Team. Se o exercício produzir impacto, evento fora do plano ou sinal ambíguo que possa representar incidente real, pare, sinalize o facilitador e siga o processo de resposta institucional.

## Avaliação da telemetria e detecção

Verifique separadamente se o evento foi produzido, coletado, normalizado, correlacionado, alertado, priorizado e encaminhado. Uma falha em qualquer etapa não deve ser descrita genericamente como "o SOC não detectou". Confirme timezone, ingestão, schema, filtros, versão da regra e owner.

Registre resultado como passou, falhou ou inconclusivo com evidência e confiança. Meça latência, contexto útil, precisão, volume de ruído e capacidade de triagem. Não altere regra ativa durante o exercício sem change aprovado, revisão por pares, teste e rollback.

## Debrief e melhoria

Faça revisão sem culpabilização com equipes participantes: objetivo, resultado, divergências, impacto, decisões e lacunas. Cada ação corretiva deve ter responsável, prazo, dependência e critério observável de conclusão. Preserve somente evidências necessárias, sanitizadas e com retenção acordada; confirme cleanup de artefatos de teste.

Reteste depois de aprovação e compare com a linha de base. Declare cobertura e pontos não testados. O encerramento deve registrar melhorias validadas, riscos residuais e quem aceitou esses riscos; a execução da simulação, por si só, não prova eficácia.
