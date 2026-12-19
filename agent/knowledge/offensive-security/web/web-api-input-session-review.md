# Revisão de entradas e sessões web/API

Este guia cobre controles de entrada e sessão em aplicações próprias ou autorizadas. A validação deve ser feita no servidor, usando dados sintéticos e casos de teste não destrutivos.

## Entradas e respostas

- Valide tipo, tamanho, formato e valores aceitos conforme o contrato.
- Use consultas parametrizadas e APIs seguras do framework.
- Codifique saída conforme o contexto de renderização.
- Evite mensagens de erro que exponham stack traces, queries, caminhos ou secrets.
- Minimize campos retornados pela API.
- Não use payloads destrutivos ou tentativas para executar comandos.

## Sessões e tokens

- Revise expiração, logout e invalidação após eventos sensíveis com contas de teste.
- Confira atributos de cookies e proteção de tokens sem registrar seus valores.
- Teste somente fluxos documentados e autorizados.
- Não reutilize credenciais reais nem compartilhe tokens no chat.

## Validação

Compare um caso válido e um caso de teste inválido de baixo impacto. Registre o comportamento esperado e observado sem guardar dados pessoais. Se o teste mudar estado ou retornar informações inesperadas, interrompa e consulte o responsável.

## Validação contextual

Valide tipo, comprimento, conjunto de valores e relações entre campos no servidor. Use parametrização para consultas e APIs seguras de framework para comandos e serialização. Codifique saída conforme o local de renderização; validação de entrada não substitui codificação de saída.

Para JSON, confirme limites de tamanho, campos inesperados, campos obrigatórios e tipos. Rejeite ou ignore atributos não permitidos segundo contrato explícito. Erros devem ser consistentes e não revelar stack traces, queries, caminhos internos ou configuração.

## Sessões e proteção de estado

Revise expiração, renovação, logout, invalidação após troca de senha e proteção de ações contra CSRF conforme o mecanismo de sessão. Cookies e tokens devem ser tratados como secrets nas capturas; não registre valores para provar um controle.

## CORS e limites de recursos

Verifique se origens e métodos permitidos correspondem às necessidades. CORS não substitui autenticação, autorização nem CSRF protection. Revise limites de tamanho, paginação e timeouts por configuração ou testes de baixo volume; não faça stress test sem projeto separado e autorização.

## Casos de teste

Cubra entrada válida, formato inválido, campo inesperado, usuário não autorizado, sessão expirada e erro de dependência. Use ambiente de teste e dados sintéticos, medindo que o fluxo legítimo permanece funcional.
