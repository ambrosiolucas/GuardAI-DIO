# Avaliação de segurança mobile

Este guia orienta revisão defensiva de aplicativos móveis próprios ou explicitamente autorizados. Considere aplicativo, sistema operacional, backend, identidade e ciclo de distribuição como partes do mesmo fluxo.

## Escopo

Defina aplicativo e build, plataforma e versão, emulador/dispositivo, contas de teste, backend incluído, permissões de teste e exclusões. Autorização para o app cliente não inclui automaticamente APIs, serviços de terceiros ou dados de usuários reais.

## Áreas de revisão

- Permissões e componentes expostos no manifesto.
- Armazenamento local, backups, logs e clipboard.
- Sessões, tokens e ciclo de vida de autenticação.
- Deep links, intents e comunicação entre apps.
- TLS, validação de certificados e chamadas ao backend.
- Configuração de build, assinatura e distribuição.
- Tratamento de erros e privacidade.

## Método

Comece por código, documentação e configuração. Depois use emulador ou dispositivo dedicado com dados fictícios. Compare comportamento esperado e observado com o menor teste possível. Não tente contornar controles de um app de terceiros nem acesse informações fora do conjunto de teste.

Registre versão e ambiente, evidência sanitizada, limitações e recomendações. Mudanças precisam de revisão e reteste em build apropriado; não publique automaticamente.

## Contexto da plataforma

Considere versão mínima e alvo do sistema, modelo de distribuição, assinatura, configurações de build e permissões concedidas pelo usuário. Diferencie comportamento do app de controles garantidos pelo sistema operacional e pelo backend.

## Roteiro de revisão

1. Compare manifestos/configurações de build com a funcionalidade declarada.
2. Identifique dados e credenciais que ficam no dispositivo.
3. Revise autenticação, autorização e expiração com contas sintéticas.
4. Mapeie intents/deep links e componentes acessíveis por outros apps.
5. Revise tráfego com backend de teste e tratamento de erros.
6. Confirme build, assinatura e processo de distribuição.

## Evidência e correção

Registre app/build, dispositivo, estado inicial, conta fictícia e passos mínimos. Masque tokens, IDs e conteúdo pessoal. Recomendações devem apontar um controle do app, sistema ou backend; valide em build de teste e verifique efeitos colaterais em fluxos legítimos.
