# Revisão segura de aplicações web

Use este guia para revisar aplicações próprias ou ambientes web explicitamente autorizados, concentrando-se nos controles do lado servidor.

## Fluxos e controles

- Mapeie páginas e ações dentro do escopo, incluindo fluxos autenticados com contas de teste.
- Verifique se cada ação sensível aplica autorização no servidor.
- Confira validação de entrada e codificação da saída conforme o contexto.
- Revise tratamento de sessão, erros, uploads e redirecionamentos.
- Observe configurações de segurança e exposição de detalhes internos.
- Considere limites de requisições sem gerar carga ou indisponibilidade.

## Verificações prudentes

Use apenas variações benignas em valores sintéticos, dentro dos formulários e fluxos autorizados. Não tente ler dados de terceiros, executar comandos, alterar estado persistente ou explorar uma falha além da evidência mínima necessária.

Se uma resposta indicar dado inesperado, pare a navegação e registre somente o mínimo sanitizado. Peça aprovação antes de iniciar proxy, scanner ou qualquer ferramenta ativa.

## Resultado

Documente fluxo, conta sintética, controle esperado, observação e limitação. Recomende correção ligada à causa-raiz e reteste os casos permitido e negado.

## Revisão por etapa do fluxo

Para cada ação sensível, acompanhe:

1. Identidade e sessão que iniciam a solicitação.
2. Validação da entrada no servidor.
3. Decisão de autorização para a ação e o objeto.
4. Operação em banco, fila, arquivo ou serviço externo.
5. Codificação dos dados retornados.
6. Registro de auditoria e tratamento de erro.

Isso ajuda a encontrar validações feitas apenas no cliente, checagens de autorização incompletas e saída contextual inadequada.

## Configurações de navegador

Revise CORS, cookies, CSRF e headers com base no modelo de autenticação e nos fluxos reais. CORS controla quais origens de navegador podem ler respostas; não autentica usuários. CSP reduz alguns impactos, mas não corrige a origem de uma injeção.

## Evidência e impacto

Use uma sessão e dados sintéticos. Registre ação, papel, objeto de teste, resposta esperada e resposta observada. Não demonstre impacto acessando dados reais, persistindo alterações ou contornando controles fora do escopo.

## Correção

Corrija o controle no ponto de confiança apropriado: autorização no servidor, parametrização para acesso a dados, codificação contextual para saída, validação no limite e configurações de sessão. Adicione testes automatizados para regressão e casos positivos/negativos.
