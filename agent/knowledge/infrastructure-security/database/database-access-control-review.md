# Revisão de acesso a bancos de dados

Esta revisão analisa quem pode conectar-se ao banco e quais ações cada identidade pode realizar. Use documentação, grants exportados de forma sanitizada ou consultas de metadados aprovadas; não leia tabelas de negócio.

## Identidades e privilégios

- Separe contas humanas, aplicações, tarefas administrativas e serviços.
- Prefira autenticação gerenciada e credenciais temporárias quando suportadas.
- Restrinja permissões por schema, objeto e operação necessária.
- Evite contas compartilhadas e privilégios administrativos para aplicações.
- Revise usuários inativos, papéis herdados e grants amplos com seus proprietários.
- Considere controles por linha/tenant quando o modelo de dados exigir isolamento.

## Caminhos de acesso

- Limite conexões às redes e workloads necessários.
- Proteja interfaces administrativas e autenticação de operadores.
- Não exponha o banco diretamente à internet quando não for necessário.
- Mantenha segredos fora do código, imagens, logs e repositórios.

## Verificação segura

Faça revisão com uma identidade de leitura aprovada e escopo mínimo. Não tente usar credenciais de terceiros, enumerar dados, testar bypass de autenticação ou revogar acessos. Mudanças de privilégio precisam de responsável, aprovação, plano de reversão e teste de aplicação.

Registre identidade/papel em termos não sensíveis, permissões efetivas, evidência, exceções e risco residual.

## Separação de funções

Separe operadores de banco, administradores de plataforma, aplicações e usuários de relatório. Contas de aplicação devem receber somente operações necessárias; acesso administrativo deve ser excepcional, auditado e concedido por processo definido.

## Avaliação por camadas

Revise acesso à rede, autenticação no serviço, papel no banco, permissões de schema/objeto e controles da aplicação. Uma camada não corrige a ausência de outra: rede privada não prova autorização, e credenciais válidas não devem receber privilégio amplo.

## Matriz de permissões

Para cada papel, registre recursos, operações, finalidade, proprietário e aprovação. Procure permissões herdadas, wildcard, acesso entre ambientes e contas sem dono. Não assuma que um grant é desnecessário sem validar dependências com a equipe.

## Contas de emergência

Documente finalidade, armazenamento seguro, controle dual quando aplicável, monitoramento e processo de rotação de contas break-glass. Não exponha credenciais em exemplos nem teste-as sem procedimento aprovado.
