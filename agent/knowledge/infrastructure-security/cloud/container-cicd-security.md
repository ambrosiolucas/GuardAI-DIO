# Segurança de containers e CI/CD

Containers e pipelines podem carregar privilégios e secrets para produção. Revise configurações próprias ou autorizadas, começando por arquivos de build e políticas em modo de leitura.

## Containers e imagens

- Use imagens de origem confiável e mantenha dependências atualizadas.
- Evite execução como root e privilégios/capabilities desnecessários.
- Restrinja filesystem gravável, recursos e acesso a sockets do host.
- Não inclua secrets em imagem, camadas, argumentos de build ou logs.
- Use análise de imagem como apoio e valide alertas no contexto.

## Pipelines

- Limite tokens e identidades do runner ao trabalho necessário.
- Separe permissões de build e deploy.
- Proteja mudanças em workflows e aprovações de produção.
- Não execute código de pull request não confiável com credenciais privilegiadas.
- Revise dependências de ações/plugins e a origem dos artefatos.

## Mudanças seguras

Teste em ambiente isolado, use dados fictícios e registre evidências. Não execute deploy, altere permissões de runner ou revogue secrets sem aprovação, plano de reversão e responsável definido.

## Proveniência de artefatos

Registre de onde vêm imagem, dependências e artefato de build, quem pode publicá-los e como são promovidos entre ambientes. Use lockfiles, revisão de origem e mecanismos de integridade oferecidos pela plataforma. Um scan limpo não garante que o artefato veio de um processo confiável.

## Isolamento de pipeline

Separe runners e credenciais por projeto e ambiente. Revise triggers de pull request, permissões do token do job, armazenamento de artefatos e aprovação de deploy. Código não confiável não deve receber secrets de produção nem acesso ao socket/host.

## Findings e exceções

Priorize por exposição, privilégio do runtime, uso efetivo da dependência e criticidade do pipeline. Registre exceções com justificativa e prazo. Teste controles em runner isolado; não publique imagens ou altere jobs de produção sem aprovação.
