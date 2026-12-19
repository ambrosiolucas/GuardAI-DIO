# Armazenamento e permissões em aplicativos mobile

Este guia ajuda a revisar como um aplicativo armazena dados e solicita capacidades do dispositivo. Faça a análise em app próprio/autorizado e com dados fictícios.

## Armazenamento

- Identifique tokens, dados pessoais, caches e arquivos temporários.
- Prefira armazenamento protegido pelo sistema operacional e minimize dados persistentes.
- Revise backups, logs, clipboard, screenshots e notificações quanto a exposição indevida.
- Invalide credenciais locais no logout e conforme o ciclo de vida da sessão.
- Não registre nem compartilhe conteúdo real coletado do dispositivo.

## Permissões

- Solicite apenas permissões necessárias à funcionalidade.
- Peça acesso no momento apropriado e explique a finalidade ao usuário.
- Trate permissões negadas e revogadas sem falhas inseguras.
- Limite componentes exportados e valide dados recebidos por intents/deep links.

## Validação

Use build de teste e dados sintéticos para confirmar o comportamento. Registre permissões, finalidade, caminho de armazenamento e controle observado. Não tente extrair dados de apps ou dispositivos que não pertencem ao escopo.

## Ciclo de vida dos dados locais

Mapeie criação, uso, cache, backup, logout, troca de conta e exclusão. Verifique se dados sensíveis ficam em arquivos temporários, banco local, logs, clipboard, screenshots ou notificações. Dados necessários offline devem ter retenção e proteção justificadas.

## Chaves e credenciais

Não embuta chaves de servidor no pacote. Tokens de sessão devem ser armazenados com APIs de proteção da plataforma e escopo/duração adequados. A proteção local não substitui revogação no servidor quando o dispositivo é perdido ou a conta é comprometida.

## Permissão por necessidade

Para cada permissão, registre funcionalidade, momento da solicitação, justificativa e comportamento sem permissão. Revise componentes exportados e deep links para garantir que dados recebidos sejam validados e operações sensíveis exijam autorização adequada.

## Casos de validação

Em build de teste, compare primeira execução, permissão negada, permissão revogada, logout e troca de conta. Use registros fictícios e não tente acessar sandbox de outro app. Documente o resultado e limitações da plataforma.
