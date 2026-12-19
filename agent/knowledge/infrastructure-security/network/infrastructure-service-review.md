# Revisão de serviços e configurações de infraestrutura

Uma revisão de serviços procura exposição desnecessária, configurações fracas e falta de manutenção em sistemas autorizados, sem tentar explorar esses serviços.

## Áreas de revisão

- Serviços e interfaces administrativas habilitados versus inventário aprovado.
- Autenticação, privilégios, contas de serviço e política de acesso.
- Configurações padrão, modo de depuração e versões suportadas.
- Atualizações, gestão de mudanças e estado de suporte.
- Criptografia de comunicação e proteção de dados armazenados.
- Logs, alertas, sincronização de horário e retenção.
- Backups, restauração e plano de recuperação.

Use documentação, configurações e ferramentas de inventário aprovadas pelo proprietário. Evite coleta de conteúdo ou alterações desnecessárias. Não faça brute force, exploração, testes de carga ou alterações de firewall.

## Achados e remediação

Descreva serviço e configuração observada, fonte da evidência, condição de risco, impacto plausível e recomendação. Diferencie uma porta ou serviço listado de uma vulnerabilidade confirmada. Mudanças precisam de aprovação, janela, teste funcional e plano de reversão.

## Ficha por serviço

Para cada serviço autorizado, registre finalidade, proprietário, ambiente, dependências, versão suportada, exposição aprovada, método de autenticação, privilégios, logs e plano de manutenção. Confirme se o inventário e a configuração têm data recente.

## Baseline e exceções

Compare com baseline aprovada para o produto e ambiente, não com uma lista genérica copiada. Registre exceções, compensações, aprovador e validade. Serviços administrativos e de dados exigem atenção especial a identidade, restrição de acesso e auditoria.

## Sinais de configuração frágil

- Serviço habilitado sem proprietário ou finalidade vigente.
- Conta padrão ou de serviço compartilhada.
- Interface administrativa exposta além do necessário.
- Debug, exemplo ou componente legado ativo.
- Ausência de logs para ações privilegiadas.
- Atualizações sem janela ou responsável.

Esses sinais iniciam investigação; confirme alcance, impacto e dependências antes de classificar ou mudar.
