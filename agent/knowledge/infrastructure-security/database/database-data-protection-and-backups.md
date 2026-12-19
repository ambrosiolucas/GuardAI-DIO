# Proteção de dados e backups de bancos

Este guia ajuda a revisar confidencialidade, integridade e recuperabilidade sem copiar dados reais para a análise.

## Proteção de dados

- Classifique dados e armazene somente o necessário.
- Use TLS em conexões apropriadas e valide certificados.
- Revise criptografia de armazenamento, snapshots, réplicas e backups.
- Separe e restrinja acesso às chaves; consulte `cryptography-and-secrets.md` para gestão de chaves.
- Masque ou anonimize dados usados em desenvolvimento e teste.
- Defina retenção e exclusão conforme políticas e requisitos aplicáveis.

Criptografia não substitui controle de acesso, gestão de chaves ou minimização de dados. Não peça ao estudante para compartilhar chaves, dumps ou registros sensíveis.

## Backups e recuperação

- Restrinja quem cria, lê, restaura ou exclui backups.
- Proteja cópias contra alteração e exclusão não autorizadas.
- Verifique cobertura, retenção, localização e monitoramento.
- Teste restauração com dados fictícios ou ambiente isolado, sob aprovação.
- Defina objetivos de recuperação e valide integridade antes de reabrir acesso.

Não baixe ou restaure backup real para fins de demonstração. Mudanças de retenção e testes de restauração podem afetar disponibilidade e exigem autorização, janela e rollback.

## Ciclo de vida e minimização

Mapeie coleta, uso, cópias, réplica, retenção e descarte dos dados. Reduza campos sensíveis em ambientes não produtivos e prefira mascaramento ou dados sintéticos. Confirme que dados expirados também são tratados em exports, snapshots e backups segundo a política.

## Recuperabilidade

Registre RPO/RTO definidos pelo negócio, frequência, retenção e dependências de restauração. Um teste de recuperação deve verificar integridade e controles de acesso, mas ocorrer em ambiente isolado e aprovado, nunca sobrescrevendo produção.

## Chaves e separação

Confirme quem pode acessar as chaves e backups; evite que uma única credencial permita alterar o banco, apagar o backup e acessar a chave de recuperação. Planeje rotação e recuperação de chaves antes de depender de criptografia para backup.

## Evidência sem conteúdo

Use políticas, metadados, status de jobs e relatórios sanitizados. Não abra objetos ou restaure dumps contendo dados reais para comprovar controles. Registre fonte, cobertura e itens que não puderam ser avaliados.
