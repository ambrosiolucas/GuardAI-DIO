# Revisão de rede e APIs em aplicativos mobile

Aplicativos mobile dependem de serviços remotos. Revise a comunicação apenas entre o app e um backend próprio ou explicitamente autorizado.

## Controles

- Proteja tráfego com TLS e validação adequada de certificados.
- Não embuta secrets permanentes no app cliente; valores no cliente podem ser extraídos.
- Aplique autenticação e autorização no servidor, incluindo por objeto.
- Limite dados retornados e evite tokens em URLs ou logs.
- Use timeouts, tratamento de erro e proteção contra repetição conforme o risco.
- Revise endpoints de debug e configuração de build para evitar apontar a produção por engano.

## Teste controlado

Use ambiente local ou staging aprovado, contas e objetos sintéticos. Observe apenas as requisições necessárias. Não intercepte tráfego de terceiros, contorne pinning ou acesse backend fora do escopo. Não compartilhe tokens ou dumps brutos.

Documente endpoint autorizado, controle esperado, resposta sanitizada, limitações, correção e reteste. Se aparecer tráfego inesperado ou dado real, pare e consulte o responsável.

## Configuração por ambiente

Confirme que build de desenvolvimento, teste e produção apontam para destinos apropriados e que chaves de debug não entram em release. Endpoints descobertos no pacote não são automaticamente autorizados para teste.

## Identidade e dados

O servidor deve validar identidade e autorização de cada objeto; o cliente não é autoridade para papel, tenant ou preço. Revise escopos e duração de tokens, respostas com dados mínimos e erros que não exponham detalhes. Use usuários e objetos fictícios.

## TLS e confiança

Verifique configurações no código e documentação do cliente TLS. Não desative validação de certificado nem instrua a contornar certificate pinning. Se a análise precisar de proxy, use apenas build e backend de teste aprovados com certificados fornecidos pelo proprietário.

## Resiliência

Revise timeout, retry, tratamento de offline e idempotência para evitar duplicação de ações. Faça testes limitados e reversíveis; não provoque perda de serviço nem envie tráfego para endpoints externos.
