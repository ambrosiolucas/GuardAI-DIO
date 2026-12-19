# Metodologia Purple Team

Purple Team é uma prática colaborativa em que quem avalia controles e quem opera defesas trabalham juntos para medir e melhorar prevenção, telemetria, detecção e resposta. Não é uma operação furtiva: objetivos, escopo e participantes são conhecidos e aprovados.

## Princípios

- Objetivo defensivo e medida de sucesso definidos antes da atividade.
- Autorização, escopo, janela, responsáveis e condição de parada documentados.
- Preferência por tabletop, dados sintéticos e ambiente isolado.
- Simulações ativas limitadas, não destrutivas e aprovadas pelo dono do sistema.
- Coordenação aberta com SOC, infraestrutura e responsáveis de serviço.
- Lições e lacunas registradas sem culpabilização.

## Ciclo

1. Escolha uma hipótese defensiva e uma técnica representada em alto nível.
2. Defina o sinal que deve ser observado e as fontes de telemetria necessárias.
3. Planeje um cenário seguro e alternativa sintética.
4. Aprove participantes, impacto, duração, monitoramento e rollback.
5. Execute uma etapa controlada e registre os resultados.
6. Revise detecção, triagem e resposta com os times.
7. Atribua melhorias e repita apenas depois de aprovação.

## Limites

Não use malware, credenciais reais, evasão, persistência, movimentação lateral, exfiltração ou ações de impacto. Não esconda simulações dos defensores nem altere produção por iniciativa própria. Uma atividade suspensa por risco inesperado não deve ser retomada sem nova revisão e aprovação.

## Papéis

- **Dono do sistema:** aprova escopo, janela e limites.
- **Equipe de emulação:** descreve a hipótese e executa apenas a ação aprovada.
- **SOC/defesa:** observa telemetria e registra detecção/triagem.
- **Facilitador:** mantém linha do tempo, coordena parada e conduz o debrief.

Uma pessoa pode exercer mais de um papel, mas aprovador e executor devem estar claros.

## Métricas e sucesso

Defina resultado observável: evento coletado, alerta gerado, contexto útil, triagem correta e encaminhamento dentro do objetivo. Meça também impacto e falsos positivos. "A atividade foi executada" não é métrica de eficácia defensiva.

## Relação com pentest

Purple Team valida controles em parceria e com conhecimento do SOC; pentest pode ter outro objetivo e autorização. Não use um exercício Purple Team para ampliar escopo ou justificar atividade furtiva.
