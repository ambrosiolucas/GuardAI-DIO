# Avaliação segura de aplicações web e APIs

Este guia define uma abordagem comum para revisar controles em aplicações web e APIs próprias ou explicitamente autorizadas. Para exercícios, prefira aplicações locais isoladas e dados sintéticos.

## Preparação

- Confirme alvo, ambiente, endpoints incluídos, contas de teste e janela.
- Registre exclusões, limite de requisições e condição de parada.
- Separe dados e contas sintéticas por função.
- Determine como preservar evidências sem registrar tokens, cookies ou dados pessoais.

## Avaliação por hipótese

1. Descreva o fluxo legítimo e o controle esperado.
2. Identifique a fronteira de confiança e a entrada relevante.
3. Escolha uma observação mínima, reversível e dentro do escopo.
4. Compare o resultado entre cenários autorizados.
5. Registre evidência, confiança, limitações e hipótese alternativa.

Avalie autenticação, autorização, validação, exposição de dados, sessão, erros e limites de recursos conforme o objetivo. Verifique controles no servidor; comportamento da interface não prova que uma API está protegida.

## Princípios de segurança operacional

- Teste somente com identidades e registros criados para o exercício.
- Não extraia dados, faça força bruta, gere carga, persista alterações ou contorne mecanismos.
- Use scanners apenas quando autorizados, limitados ao alvo e configurados conservadoramente; não os trate como prova.
- Interrompa diante de acesso inesperado, instabilidade ou dúvida de escopo.
- Não teste produção por padrão; qualquer exceção requer autorização, plano, janela e supervisão apropriados.

## Relatório e reteste

Descreva endpoint/fluxo, controle esperado, comportamento observado, evidência sanitizada, impacto, correção, reteste e limitações. Separe vulnerabilidade confirmada de alerta ou hipótese.

## Matriz de cobertura

Organize a revisão por fluxo, não apenas por ferramenta:

| Fluxo | Identidade | Controle esperado | Evidência | Estado |
|---|---|---|---|---|
| Ação pública | Sem sessão | Acesso restrito ao conteúdo público | Resposta sanitizada | Não iniciado |
| Ação autenticada | Conta de teste | Autorização no servidor | Resultado com dado sintético | Não iniciado |
| Ação administrativa | Papel de teste autorizado | Separação de privilégio | Política/configuração | Não iniciado |

Marque cada item como não iniciado, observado, confirmado, inconclusivo ou fora de escopo. A matriz ajuda a revelar lacunas sem insinuar que todos os fluxos foram testados.

## Seleção e validação de evidências

Priorize controles com impacto em dados, identidade e operações críticas. Para cada achado, preserve a menor evidência que permita repetir o teste com dados sintéticos; mascare headers, tokens, cookies e valores pessoais.

## Reteste

Confirme o caso negado e o caso legítimo após correção. Verifique se a solução foi aplicada no servidor e em todos os caminhos equivalentes, não apenas na tela ou endpoint inicialmente observado. Registre componentes não retestados.
