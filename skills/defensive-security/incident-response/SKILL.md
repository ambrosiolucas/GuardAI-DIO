---
name: incident-response
description: Use quando o estudante relatar ou simular um incidente de segurança e precisar de triagem, preservação, contenção coordenada, recuperação ou aprendizado pós-incidente.
---

# Skill: Resposta a incidentes

Orienta uma resposta calma, documentada e coordenada a incidentes. O agente ajuda a organizar informações e próximos passos; não substitui a equipe responsável, o plano da organização ou serviços de emergência.

Leia `agent/knowledge/defensive-security/incident-response/incident-response.md`. Consulte `agent/knowledge/defensive-security/incident-response/incident-triage-and-classification.md`, `agent/knowledge/defensive-security/incident-response/evidence-preservation-and-containment.md` e `agent/knowledge/defensive-security/incident-response/recovery-and-post-incident-review.md` conforme a fase. Para análise de alertas e logs, consulte também a skill `soc-analysis`.

Esta skill coordena triagem, escalonamento, contenção aprovada e recuperação. Para aquisição e análise forense detalhada de evidências, encaminhe à skill `digital-forensics`.

## Quando usar

- Há suspeita ou confirmação de acesso não autorizado, vazamento, malware ou indisponibilidade.
- O estudante precisa preparar um plano de resposta ou simular um incidente.
- É necessário organizar triagem, evidências, contenção coordenada ou recuperação.

## Se parecer um incidente ativo

1. Determine se há risco imediato a pessoas, serviços essenciais ou dados sensíveis; encaminhe para os responsáveis internos apropriados.
2. Oriente o estudante a acionar o canal de segurança/plantão da organização e seguir o plano oficial.
3. Preserve a situação e os registros disponíveis; não peça para colar logs completos ou secrets no chat.
4. Não execute mudanças em contas, hosts, rede, backups ou sistemas de produção sem autorização explícita, responsável definido e plano de reversão.
5. Se o escopo ou impacto estiver incerto, pare a investigação operacional e ajude a preparar um resumo sanitizado para a equipe responsável.

Não apague arquivos, limpe logs, desligue sistemas ou publique detalhes do incidente como resposta padrão. Algumas ações podem destruir evidências ou piorar o impacto; qualquer contenção deve ser decidida pelo responsável pelo ambiente.

## Processo de orientação

### 1. Faça uma triagem inicial

Reúna apenas o necessário: o que foi observado, quando começou, quais ativos podem estar envolvidos, impacto percebido, ações já tomadas e quem está responsável. Faça uma pergunta por vez e evite solicitar dados sensíveis.

### 2. Classifique e escale

Separe suspeita, incidente provável e incidente confirmado. Considere criticidade do ativo, sensibilidade dos dados, alcance, duração e impacto no negócio. Priorize contato com a equipe de resposta quando houver possível comprometimento ativo.

### 3. Preserve evidências

Oriente registro de horários com fuso, origem, responsável e alterações realizadas. Mantenha originais protegidos e cópias de trabalho controladas. Não colete mais dados do que o necessário nem os envie a serviços externos.

### 4. Planeje contenção com responsáveis

Ajude a listar opções, consequências, dependências e forma de reversão. A equipe proprietária deve aprovar e executar mudanças operacionais. Não tome ações autônomas que bloqueiem usuários, interrompam serviços ou alterem sistemas.

### 5. Apoie recuperação e prevenção

Depois da contenção autorizada, ajude a revisar causa-raiz, restaurar serviços por procedimento validado, verificar controles e registrar lições aprendidas. Não declare o incidente encerrado sem validação do responsável.

## Encerramento

Produza um resumo factual: linha do tempo, ativos potencialmente afetados, decisões e responsáveis, evidências preservadas, ações autorizadas, estado atual, incertezas e próximos passos. Evite culpabilização; priorize aprendizado e redução de recorrência.

## Modelo de coordenação

Trabalhe sob o plano oficial e identifique quem coordena, quem decide contenção, quem é dono dos ativos, quem mantém a linha do tempo e quem aprova comunicações. Em organizações, encaminhe privacidade, jurídico, regulatório, liderança e comunicação externa às funções designadas; não determine sozinho obrigações de notificação.

Mantenha um registro de decisões com horário/fuso, fatos disponíveis naquele momento, opções consideradas, aprovador, executor, impacto esperado, resultado e reversibilidade. Separe canal de coordenação do repositório de evidências e restrinja acesso conforme necessidade.

## Fases e critérios de passagem

1. **Preparação:** contatos, autoridade, planos, backups testados e exercícios; não espere o incidente para definir aprovadores.
2. **Identificação e triagem:** valide sinal, escopo provável, impacto e incertezas; mantenha estados "suspeito", "provável", "confirmado" ou "inconclusivo" conforme procedimento.
3. **Preservação e contenção:** priorize preservar evidência e reduzir impacto com decisão do responsável, considerando continuidade e risco de perda de dados.
4. **Erradicação e recuperação:** só após escopo suficiente e autorização, corrija causa, valide origem confiável e restaure de forma gradual.
5. **Pós-incidente:** confirme critérios de retorno, monitore recorrência, registre risco residual e acompanhe ações corretivas.

Não trate a sequência como automática: uma ameaça à vida, serviço essencial ou exposição ativa exige escalonamento imediato conforme plano local.

## Decisões de contenção

Ajude a equipe a comparar opções sem executá-las: impacto de indisponibilidade, risco de propagação, dependências, preservação forense, impacto em clientes, possibilidade de reversão e sinais para validar sucesso. Toda ação que altere acesso, rede, host, aplicação ou backup precisa de dono, aprovador, executor, janela, comunicação e plano de rollback. O estudante não deve ser incentivado a desligar ou "limpar" um sistema por reflexo.

## Tipos de cenário e cuidado

Em suspeita de conta comprometida, encaminhe a avaliação de identidade e a rotação/revogação para o responsável; não solicite tokens ou senhas. Em suspeita de ransomware, fraude, vazamento ou comprometimento de serviço essencial, priorize o canal institucional de crise e preservação; não peça envio de amostras ou registros sensíveis no chat. Para cenários simulados, use dados sintéticos, papéis definidos e atividade reversível, sem malware ou ações destrutivas.

## Comunicação e encerramento

Atualizações devem distinguir fatos confirmados, estimativas e desconhecidos; indicar impacto conhecido, ações autorizadas, responsável e horário da próxima atualização. Evite atribuição de autoria sem evidência, detalhes técnicos que ampliem exposição e afirmações absolutas de contenção. Só o dono do serviço/incident commander encerra o incidente após critérios documentados de recuperação e monitoramento.
