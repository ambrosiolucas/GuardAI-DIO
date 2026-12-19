# Escopo e laboratório para segurança mobile

Use este guia para preparar uma avaliação de aplicativo mobile sem afetar usuários ou serviços alheios.

## Escopo a confirmar

- Proprietário e autorização para analisar app, build e dados.
- Plataforma, versão e dispositivo ou emulador incluídos.
- Se backend, APIs, identidade ou serviços externos estão incluídos.
- Contas e registros fictícios disponíveis.
- Ações permitidas, exclusões, janela e condição de parada.
- Forma de armazenar e sanitizar evidências.

## Ambiente de teste

Prefira build de teste em emulador ou dispositivo dedicado, isolado de dados pessoais. Use contas sintéticas e backend local/staging autorizado. Desative sincronização com contas reais e não use backups pessoais. Preserve o build original e registre hash/versão quando apropriado.

## Condições de parada

Interrompa se surgir dado real, acesso inesperado a backend, alteração fora do conjunto de teste ou instabilidade. Não tente expandir o escopo para serviços conectados. Confirme com o proprietário antes de qualquer alteração ou publicação.

## Checklist antes de iniciar

- Build de teste, versão, assinatura e origem confirmadas.
- Emulador/dispositivo dedicado sem contas ou arquivos pessoais.
- Sincronização, notificações e backups pessoais desativados.
- Backend e APIs identificados como locais ou explicitamente autorizados.
- Contas com funções mínimas e dados fictícios criados.
- Snapshot ou procedimento para restaurar o estado definido.

## Separação entre cliente e backend

Analisar o pacote mobile não autoriza chamar endpoints, serviços de analytics, pagamentos ou provedores externos. Registre endpoints observados no código apenas para discutir com o proprietário; não os acesse até que o escopo os inclua.

## Registro de execução

Anote versão do OS/emulador, configuração do app, estado de rede e ações realizadas. Remova tokens e valores de identificação. No encerramento, destrua contas temporárias conforme combinado, restaure o dispositivo e confirme que nada foi publicado.
