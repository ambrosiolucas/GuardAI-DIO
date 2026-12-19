# Auditoria e hardening de bancos de dados

Auditoria registra atividades relevantes; hardening reduz superfície e configurações desnecessárias. A revisão deve preservar operação e confidencialidade.

## Auditoria e monitoramento

- Registre autenticações, mudanças de privilégios, alterações administrativas e eventos definidos pela política.
- Proteja logs contra alteração, limite acesso e defina retenção.
- Evite gravar senhas, tokens, valores sensíveis de consultas ou dados pessoais em excesso.
- Sincronize horários e mantenha origem e contexto dos eventos.
- Alimente alertas úteis para tentativas anormais e mudanças críticas, com processo de triagem.

## Hardening

- Use versões suportadas e aplique atualizações pelo processo de mudança.
- Remova contas, extensões e serviços que não são necessários, após confirmar dependências.
- Desative configurações de demonstração/debug em ambientes reais.
- Restrinja interfaces administrativas, conexões e privilégios.
- Revise configuração de TLS, autenticação, backups e recuperação conforme orientação do fornecedor.

## Mudanças seguras

Faça primeiro uma revisão de leitura e identifique impacto de cada recomendação. Não reinicie, atualize, altere parâmetros ou desative recursos sem aprovação e plano de reversão. Valide em staging, registre baseline e confirme aplicação e monitoramento após a mudança.

## Baseline de auditoria

Defina eventos mínimos por risco: autenticação administrativa, mudanças em privilégios, DDL, acesso a dados sensíveis quando permitido por política e alterações de configuração. Evite registrar valores de parâmetros que contenham dados pessoais ou credenciais.

Teste se logs são coletados, têm horário confiável, acesso restrito, retenção definida e alertas com responsável. Falta de evento pode ser lacuna de instrumentação, não confirmação de que a ação não ocorreu.

## Hardening por mudança controlada

Associe cada recomendação ao baseline do fabricante e ao perfil do workload. Mudanças de parâmetros podem alterar compatibilidade, desempenho e disponibilidade; teste em staging e compare comportamento antes/depois. Documente aprovador, janela e retorno ao estado anterior.

## Atualização e gestão de exceções

Mantenha versão e status de suporte, advisories aplicáveis, janela de patch e dependências. Exceções devem ter compensação, proprietário e data de revisão. Não aplique atualização automaticamente em produção sem teste de compatibilidade e aprovação.
