# Timeline e relatório forense

Uma timeline organiza eventos de fontes autorizadas para responder uma pergunta investigativa. Ela não transforma coincidência temporal em causalidade e depende da qualidade dos relógios e da cobertura das fontes.

## Construção da timeline

Para cada registro, preserve timestamp original, timezone declarado, fonte, identificador do evento, entidade envolvida e descrição sanitizada. Guarde em separado qualquer timestamp normalizado e o método de conversão.

Verifique:

- Fuso horário, horário de verão, precisão e sincronização de cada sistema.
- Atraso de ingestão versus horário do evento.
- Mudanças de relógio, reinicializações e fontes que arredondam timestamps.
- Eventos duplicados, reprocessados, agregados ou com retenção incompleta.
- Diferença entre horário do evento, gravação, coleta e análise.

Uma tabela útil contém horário original, horário normalizado, fonte, fato observado, hipótese associada e confiança. Não invente horários ausentes; represente intervalos e incertezas.

## Correlação

Use identificadores e contexto disponíveis para comparar fontes sem expor dados desnecessários. Declare quando a correlação depende de um relógio impreciso, NAT, identidade compartilhada ou campo ausente. Procure explicações alternativas e evidência que poderia refutar a hipótese.

## Relatório

Inclua:

- Pergunta, autoridade, escopo, período e fontes analisadas.
- Procedimentos, ferramentas/versões e cadeia de custódia relevante.
- Fatos observados, timeline, inferências e confiança claramente separados.
- Limitações, gaps de retenção, timezone e itens não analisados.
- Conclusão proporcional à evidência e próximos passos autorizados.

Não atribua autoria, intenção ou causa com base em uma única fonte. Não publique conteúdo bruto, credenciais, dados pessoais ou detalhes desnecessários. Compartilhe conforme necessidade de saber, retenção e política da organização.
