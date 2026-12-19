# Fundamentos de forense digital

Forense digital é a preservação, aquisição, análise e comunicação de evidências digitais de forma documentada e reproduzível. O objetivo é responder perguntas autorizadas sem comprometer integridade, privacidade ou admissibilidade.

## Princípios

- **Autoridade e escopo:** saiba quem autorizou, quais fontes estão incluídas e qual pergunta precisa ser respondida.
- **Integridade:** preserve originais conforme política, trabalhe em cópias controladas e documente transformações.
- **Cadeia de custódia:** registre coleta, operador, horários, transferências, acesso e armazenamento.
- **Reprodutibilidade:** anote ferramentas, versões, parâmetros relevantes e limitações.
- **Minimização:** colete e exponha somente dados necessários, com controle de acesso e retenção.
- **Separação de fatos e inferências:** uma timeline sugere correlação; sozinha não prova causalidade nem autoria.

## Fases da investigação

1. Receber o mandato e entender a questão investigativa.
2. Identificar fontes possíveis e risco de perda/alteração, incluindo volatilidade.
3. Planejar preservação e aquisição com responsável habilitado.
4. Verificar integridade e armazenar evidência com acesso restrito.
5. Analisar cópias de trabalho e correlacionar artefatos com contexto.
6. Documentar hipóteses, fontes, limitações e conclusões.
7. Revisar resultados, comunicar aos destinatários autorizados e cumprir retenção/descarte.

## Relação com resposta a incidentes

Incident Response coordena triagem, comunicação e decisões de contenção/recuperação. Forense digital foca em evidências, aquisição, análise e conclusão técnica. As atividades podem ocorrer em paralelo, mas contenção pode alterar evidências; coordene decisões com o incident commander e o responsável forense. Não atrase ações necessárias à segurança de pessoas/serviços essenciais, mas registre quem decidiu e por quê.

## Tipos de fonte

Conforme o mandato, fontes podem incluir imagens de disco, metadados de arquivos, registros de sistema/aplicação, dados de identidade, telemetria de rede, backups, logs de cloud e dispositivos móveis. Cada fonte tem cobertura, retenção, timezone, vieses e risco de privacidade próprios. A ausência de um artefato pode significar falta de coleta, expiração ou configuração, não necessariamente ausência do evento.

## Resultados

Uma conclusão deve responder à pergunta original, identificar fontes e método, declarar grau de confiança e ressalvas e listar o que não foi possível determinar. Atribuição, intenção e cronologia exata exigem evidência suficiente e contexto; não extrapole de metadados isolados.

## Limites

Não adquira dados de dispositivos, contas ou serviços sem autorização formal. Não burle autenticação/criptografia, altere timestamps, execute evidências suspeitas ou carregue conteúdo bruto em serviços públicos. Envolva equipe forense, jurídico e privacidade quando houver requisitos legais ou dados sensíveis.
