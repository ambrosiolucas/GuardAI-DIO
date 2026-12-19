# Revisão de autorização em APIs

Esta revisão verifica se a API aplica permissões no servidor para cada função, ação e objeto. Faça-a somente em API própria ou autorizada, com duas ou mais identidades e registros sintéticos preparados para o teste.

## Matriz de autorização

Antes do teste, registre:

- Papéis de teste e capacidades esperadas.
- Objetos fictícios pertencentes a cada papel.
- Operações permitidas e negadas.
- Resposta segura esperada em caso de negação.

Compare apenas as contas e objetos sintéticos incluídos no escopo. Não use IDs reais, enumere objetos ou tente recuperar dados de outros usuários.

## Controles

- Permissão é verificada no servidor em cada operação.
- Propriedade do objeto é verificada, não inferida por identificador.
- Campos aceitos para leitura e alteração são limitados.
- Erros não revelam dados ou detalhes internos desnecessários.
- Tokens têm escopo e validade apropriados para a operação.

## Evidência e parada

Guarde status, identificadores sintéticos e campos não sensíveis. Se a resposta incluir informação fora do conjunto de teste, não a explore; interrompa e avise o responsável. Documente premissas, resultado, impacto plausível e reteste após correção.

## Cobertura de operações

Considere cada combinação de papel, ação e recurso para leitura, listagem, criação, alteração e remoção. Verifique também campos sensíveis e relações entre recursos. Uma validação em uma rota não prova que rotas equivalentes aplicam a mesma regra.

## Contexto multi-tenant

Quando a API separa clientes/tenants, identifique o tenant associado à identidade no servidor e confirme que ele não é confiado apenas por campo enviado pelo cliente. Use tenants e objetos fictícios preparados pelo responsável; não procure ou acesse IDs de clientes reais.

## Sinais de implementação frágil

- Autorização ocorre na interface, mas não na API.
- Checagem é feita na criação, mas não em operações posteriores.
- Permissões dependem de identificador imprevisível.
- Campos extras são aceitos sem regra explícita.
- Negação retorna detalhes do objeto ou existência de registros.

Confirme cada sinal com código, política ou teste autorizado antes de classificar como falha.

## Remediação e regressão

Centralize políticas reutilizáveis, aplique-as junto à operação de domínio e use negação por padrão. Automatize a matriz de acesso com dados sintéticos. Após a correção, teste tanto acesso legítimo quanto negado e avalie se auditoria identifica decisões relevantes.
