# Identidade e controle de acesso

Este guia cobre autenticação, autorização, sessões e privilégios. Identidade responde "quem é você?"; autorização responde "o que você pode fazer?".

## Autenticação

- Use mecanismos estabelecidos pelo framework ou provedor de identidade, evitando criar protocolos próprios.
- Exija autenticação multifator para contas administrativas e ações de alto impacto quando possível.
- Armazene senhas com algoritmos próprios para hashing de senhas, salt único e parâmetros adequados; não use criptografia reversível nem hash rápido genérico como substituto.
- Reduza enumeração de contas e aplique controles proporcionais contra tentativas automatizadas sem bloquear indevidamente usuários legítimos.
- Defina processos seguros para recuperação de conta e rotação de credenciais.

## Sessões e tokens

- Gere identificadores de sessão imprevisíveis e invalide-os ao sair, trocar senha ou alterar privilégios.
- Proteja cookies de sessão com `Secure`, `HttpOnly` e uma política `SameSite` adequada.
- Defina expiração e renovação proporcionais ao risco e à experiência do produto.
- Não coloque tokens em URLs, logs ou armazenamento acessível a scripts quando uma opção mais segura estiver disponível.
- Trate tokens como credenciais: limite escopo, audiência e duração; revogue-os quando expostos.

## Autorização

- Negue por padrão e conceda somente permissões necessárias.
- Verifique autorização no servidor em cada chamada e para cada recurso.
- Não use identificadores difíceis de adivinhar como substituto de autorização.
- Separe papéis administrativos e rotinas comuns.
- Revise permissões de contas de serviço e integrações; elas também podem ser abusadas.
- Registre alterações importantes de privilégios com contexto suficiente para auditoria.

## OAuth e OpenID Connect

- OAuth é um protocolo de autorização; OpenID Connect acrescenta uma camada de identidade.
- Use bibliotecas e fluxos atuais recomendados para o tipo de cliente.
- Valide emissor, audiência, assinatura, expiração e demais atributos relevantes dos tokens.
- Restrinja URLs de redirecionamento a valores previamente registrados.
- Não confunda receber um token válido com autorizar toda ação solicitada pelo usuário.

## Revisão de acesso

Ao investigar um problema de acesso, desenhe:

1. Identidade autenticada.
2. Recurso solicitado e seu proprietário.
3. Política que decide acesso.
4. Ponto no servidor onde a política é aplicada.
5. Resultado esperado para usuário autorizado e não autorizado.

Teste as regras com contas e dados fictícios em ambiente controlado. Evite usar dados reais de outros usuários.

## Sinais de risco

- Interface oculta usada como única proteção.
- Checagem de permissão somente na criação, mas não na leitura ou alteração.
- IDs previsíveis sem checagem de propriedade.
- Token sem expiração, escopo amplo ou compartilhado entre ambientes.
- Conta de serviço com privilégios administrativos desnecessários.
- Sessão que continua válida depois de uma troca de senha ou logout.

## Ciclo de vida de identidade

Trate identidade como um ciclo: provisionar, verificar, conceder acesso, revisar, alterar e remover. Mudanças de função devem atualizar privilégios; desligamento de usuário deve encerrar sessões e revogar credenciais conforme o processo da organização.

Use contas de serviço específicas por workload, proprietário identificável, finalidade documentada e credenciais não interativas quando possível. Evite contas compartilhadas e privilégios permanentes para tarefas temporárias.

## Matriz de autorização

Para ações críticas, faça uma tabela com:

- Papel ou identidade de teste.
- Recurso e proprietário fictício.
- Ação permitida ou negada.
- Regra que decide a autorização.
- Resultado esperado e evento de auditoria.

Teste em ambiente controlado com identidades e recursos sintéticos. Uma tela escondida ou um identificador imprevisível não prova autorização correta.

## Resposta a credenciais expostas

Não peça que o estudante cole credenciais. Se uma senha, token ou chave aparecer em evidência, trate como exposta: limite a divulgação, avise o responsável e siga o processo aprovado para revogação/rotação. Analise logs de uso com acesso autorizado e preserve evidências antes de limpeza ou mudança.
