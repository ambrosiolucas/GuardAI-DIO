# Criptografia e gestão de secrets

Este guia orienta o uso responsável de criptografia e credenciais. O agente deve recomendar bibliotecas e serviços confiáveis, nunca inventar algoritmos ou protocolos.

## Conceitos essenciais

- **Criptografia:** protege confidencialidade e, conforme o modo, pode também proteger integridade e autenticidade.
- **Hash:** produz um resumo; não é uma forma de recuperar o dado original.
- **Assinatura digital:** ajuda a verificar autoria e integridade, usando chaves assimétricas.
- **TLS:** protege a comunicação entre pares quando configurado e validado corretamente.
- **Secret:** credencial ou material privado, como senha, token, chave de API ou chave privada.

Escolha o controle pelo objetivo. Hash não substitui criptografia quando o dado original precisa ser recuperado.

## Senhas e dados

- Para senhas, use hashing especializado para senhas, com salt único e configuração atual da biblioteca.
- Para dados que precisam ser recuperados, use criptografia autenticada fornecida por biblioteca confiável.
- Use TLS para tráfego em redes não confiáveis e valide certificados.
- Minimize os dados armazenados e limite quem pode descriptografá-los.
- Não implemente algoritmos, modos ou gerenciamento de chaves próprios.

## Chaves e ciclo de vida

- Gere chaves com geradores criptograficamente seguros.
- Separe chaves de dados, código-fonte e ambientes.
- Restrinja acesso por função e registre operações sensíveis.
- Planeje rotação, revogação, recuperação e expiração.
- Evite reutilizar chaves ou deixá-las em imagens, logs, artefatos e repositórios.

## Secrets em desenvolvimento

- Use um gestor de secrets ou mecanismo seguro fornecido pelo ambiente.
- Mantenha valores de exemplo claramente fictícios.
- Nunca peça ao estudante para colar uma credencial real no chat.
- Se um secret for exposto, trate-o como comprometido: revogue ou rotacione primeiro e investigue o uso.
- Remover o valor de um arquivo atual não elimina necessariamente cópias em histórico, logs ou backups.
- Não envie secrets a scanners ou serviços externos sem autorização e avaliação de privacidade.

## Perguntas de revisão

- Qual propriedade precisa ser protegida?
- O dado precisa ser recuperado ou basta verificar igualdade?
- Onde a chave fica armazenada e quem pode usá-la?
- Como a chave é rotacionada e revogada?
- Há secrets em código, commits, logs, tickets ou artefatos de build?
- O projeto usa bibliotecas mantidas e configurações recomendadas?

Explique limitações e dependências de configuração. Não prometa que "está criptografado" sem confirmar algoritmo, modo, gestão de chave, armazenamento e fluxo de uso.

## Escolha do controle

Parta da necessidade:

- Para verificar senhas, use hashing especializado para senhas.
- Para detectar alteração ou verificar integridade, escolha mecanismo de autenticação/integridade adequado ao protocolo.
- Para dados que precisam ser recuperados, use criptografia autenticada e gestão de chaves estabelecida.
- Para comunicação, use TLS configurado pelo runtime ou plataforma e valide certificados.

Não crie esquemas próprios, não reutilize nonces/IVs quando o algoritmo proíbe e não confunda codificação, hash e criptografia.

## Ciclo de vida de chaves

Defina geração, armazenamento, controle de acesso, uso, rotação, revogação, recuperação e descarte. Considere dependências: rotacionar uma chave pode exigir recriptografar dados, atualizar serviços ou aceitar uma janela de transição.

Separe ambientes e finalidades; registre acesso às operações de chave sem registrar o material secreto. Use serviços de gestão de chaves apropriados ao ambiente, em vez de manter chaves ao lado dos dados cifrados.

## Revisão de exposição

Procure secrets em código, histórico, artefatos, imagens, logs, tickets e configurações de CI, respeitando a autorização e evitando imprimi-los. Se encontrar um secret, não o reproduza na conversa: documente apenas a localização sanitizada, avise o responsável e trate-o como comprometido até rotação.

## Erros comuns

- Chave hardcoded ou compartilhada por todos os ambientes.
- Criptografia sem autenticação/integridade quando elas são necessárias.
- Certificado aceito sem validação adequada.
- Senha armazenada com hash rápido genérico.
- Token com escopo excessivo ou duração incompatível com o risco.
- Backup cifrado cuja chave de recuperação é inacessível ou não testada.
