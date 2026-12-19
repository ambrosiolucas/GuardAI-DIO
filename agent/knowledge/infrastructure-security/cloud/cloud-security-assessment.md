# Avaliação de segurança em cloud

Este guia fornece uma abordagem defensiva para revisar contas e workloads cloud próprios ou explicitamente autorizados. Use o princípio do menor privilégio e comece por artefatos de leitura.

## Preparação

Registre provedor, organização/conta, projeto, ambientes, responsáveis, serviços incluídos e excluídos, aprovação e período. Não presuma que uma conta autorizada inclui contas de clientes, fornecedores ou ambientes conectados.

## Áreas de controle

- Identidades humanas, papéis, contas de serviço e credenciais temporárias.
- Rede, exposição pública, segmentação e caminhos administrativos.
- Armazenamento, snapshots, backups e classificação de dados.
- Máquinas virtuais, funções serverless, containers e imagens.
- Logs de auditoria, alertas, retenção e sincronização de horário.
- Infraestrutura como código e pipelines de build/deploy.

## Método

1. Use documentação, IaC, inventários e exports sanitizados.
2. Confirme quem pode acessar o quê e por qual caminho.
3. Compare configuração atual com objetivo de negócio e política aprovada.
4. Registre evidência, risco, suposição e controle compensatório.
5. Priorize por exposição, privilégios, dados e impacto.
6. Proponha correção e teste em ambiente de menor risco antes de produção.

Não execute comandos de alteração nem consultas amplas sobre dados sensíveis. Credenciais de leitura devem ser fornecidas e geridas pelo próprio ambiente, nunca coladas no chat.

## Remediação

Mudanças em cloud podem interromper serviços ou expor dados. Exija responsável, aprovação, janela, plano de reversão e validação pós-mudança. Preserve logs e trilha de auditoria. Documente áreas não acessíveis e não apresente uma revisão parcial como garantia de segurança.

## Modelo de responsabilidade compartilhada

Mapeie controles do provedor, do cliente e de fornecedores para cada serviço. Serviços gerenciados podem reduzir tarefas operacionais, mas identidade, classificação de dados, configuração e acesso ao plano de controle continuam exigindo governança do cliente.

## Postura e desvio

Compare baseline aprovada com inventário e configuração atual. Verifique hierarquia de organizações/contas, regiões usadas, ambientes, trilhas de auditoria e exceções. Um desvio deve ser confirmado com o proprietário; configurações podem ser intencionais ou depender de workloads.

## Fluxo de correção

Classifique findings por risco e confiança, atribua proprietário e prazo e valide em conta não produtiva. Para mudanças em produção, exija change request, dependências mapeadas, aprovação, janela, rollback e revisão posterior. Não aplique remediação automática de scanner.

## Entrega

Resuma contas e serviços incluídos, fontes consultadas, cobertura, achados priorizados, evidências sanitizadas, riscos residuais e itens inacessíveis. Diferencie falha de política, recurso exposto, ausência de telemetria e falta de evidência.
