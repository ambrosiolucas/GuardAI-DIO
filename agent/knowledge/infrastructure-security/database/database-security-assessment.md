# Avaliação de segurança de bancos de dados

Este guia orienta revisão defensiva de bancos de dados próprios ou explicitamente autorizados. Abrange bancos relacionais, NoSQL e serviços gerenciados sem substituir a documentação específica do produto.

## Preparação

Registre engine/serviço, versão, ambiente, proprietário, finalidade, escopo, fontes aprovadas e exclusões. Identifique a classificação dos dados sem copiar registros. Em ambientes produtivos, prefira revisão de configuração sanitizada e acesso de leitura formalmente aprovado.

## Domínios de controle

- Identidades humanas e de serviço, papéis, privilégios e autenticação.
- Exposição de rede e caminhos administrativos.
- Proteção de dados em trânsito, em repouso, em backups e em réplicas.
- Auditoria, monitoramento, retenção e sincronização de horário.
- Atualizações, configuração segura e gestão de mudanças.
- Consultas e integrações da aplicação, inclusive uso de parâmetros.

## Método

1. Confirme a pergunta e use o menor conjunto de metadados/configuração necessário.
2. Revise permissões e caminhos de acesso sem ler dados de negócio.
3. Compare políticas com o princípio do menor privilégio e requisitos do sistema.
4. Registre evidência sanitizada, fonte, incerteza e impacto.
5. Priorize correções considerando exposição, criticidade e risco de mudança.
6. Valide a correção em ambiente de teste ou processo formalmente aprovado.

Não execute comandos destrutivos, alterações de schema, extração em massa ou testes de carga. Nunca cole credenciais, dados pessoais ou resultados sensíveis no chat. Uma revisão parcial não comprova que o banco está seguro.

## Contexto do banco

Identifique se o banco é gerenciado, self-hosted, primário, réplica ou warehouse; quem o opera; quais aplicações dependem dele; e qual classificação de dados se aplica. Disponibilidade e requisitos de negócio podem tornar mudanças de configuração arriscadas.

## Avaliação por risco

Considere exposição de rede, privilégio efetivo, sensibilidade e volume dos dados, possibilidade de alteração/exclusão, detecção e recuperabilidade. Separe:

- **Achado confirmado:** evidência suficiente e contexto validado.
- **Risco de configuração:** condição presente, mas alcance/impacto ainda precisam de validação.
- **Lacuna de evidência:** informação indisponível ou fora do escopo.

## Plano de saída

Entregue resumo, engine/versão/ambiente, fontes de evidência, achados priorizados, controles compensatórios, mudanças recomendadas, responsável, validação e limitações. Não declare compliance ou segurança total com base em uma checklist isolada.
