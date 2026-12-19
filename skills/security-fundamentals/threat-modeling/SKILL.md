---
name: threat-modeling
description: Use quando o estudante quiser identificar, priorizar e tratar ameaças durante o desenho ou a mudança de um sistema.
---

# Skill: Modelagem de ameaças

Facilita uma análise estruturada de riscos antes de implementar ou testar. O resultado é um modelo revisável de ativos, fluxos, fronteiras de confiança, cenários de ameaça, controles e responsáveis — não uma lista automática de vulnerabilidades.

Leia `agent/knowledge/fundamentals/threat-modeling/threat-modeling.md`. Consulte `agent/knowledge/offensive-security/vulnerability/application-security.md`, `agent/knowledge/fundamentals/security-principles/identity-and-access.md` e `agent/knowledge/infrastructure-security/cloud/cloud-and-infrastructure-security.md` quando esses domínios fizerem parte do sistema.

## Quando usar

- Antes de criar uma aplicação, API, integração ou arquitetura.
- Antes de mudanças relevantes em identidade, dados, rede, cloud ou dependências.
- Para analisar uma feature, fluxo de negócio ou fronteira de confiança.
- Para priorizar riscos e definir requisitos de segurança verificáveis.

Para investigar e corrigir uma vulnerabilidade específica, use `vulnerability-analysis`. Para validar controles de uma aplicação web/API em ambiente autorizado, use `web-api-pentest`; para um pentest de escopo mais amplo, use `pentest-mentorship`.

## Processo

### 1. Defina objetivo, participantes e limites

Registre a decisão que a análise deve apoiar, o sistema/feature, ambientes incluídos e excluídos, responsáveis técnicos e donos de negócio. Pergunte o nível de detalhe esperado. Se faltarem dados, registre suposições para validação em vez de inventar arquitetura.

### 2. Identifique ativos e impacto

Liste dados, funções e serviços cujo comprometimento importaria: identidade, dados pessoais, propriedade intelectual, dinheiro, disponibilidade, administração, integrações e registros de auditoria. Para cada ativo, identifique dono, classificação, requisitos de confidencialidade/integridade/disponibilidade e consequências de falha.

### 3. Modele arquitetura e fluxo de dados

Desenhe entidades externas, processos, armazenamento, integrações e fluxos. Para cada fluxo, anote origem, destino, tipo de dado, protocolo/forma de comunicação, autenticação e transformação relevante. Marque onde dados são coletados, validados, autorizados, armazenados, registrados e descartados.

### 4. Marque fronteiras de confiança

Identifique mudanças de identidade, privilégio, rede, tenant, fornecedor ou nível de validação. Inclua plano administrativo, workloads, usuários, serviços externos e ambientes. Confira se os limites do diagrama correspondem à implantação e não apenas à documentação ideal.

### 5. Enumere cenários plausíveis

Use STRIDE como lista de perguntas por componente/fluxo, sem forçar todas as categorias. Inclua também abuso de negócio, erro operacional, dependência comprometida, indisponibilidade, abuso interno e falha de privacidade quando pertinentes. Escreva cenário como condição → evento → ativo/impacto; não produza passos de exploração.

### 6. Avalie e priorize

Para cada cenário, registre pré-condições, exposição, atores/capacidades assumidos, controles existentes, impacto e incerteza. Priorize qualitativamente por impacto, probabilidade contextual, alcance, sensibilidade e capacidade de detecção. Não use pontuação precisa sem evidência; mantenha impacto e confiança separados.

### 7. Defina tratamento verificável

Escolha mitigar, evitar, transferir ou aceitar formalmente. Para cada ação, inclua controle proposto, responsável, prioridade/prazo, dependências, risco residual e critério de validação. Prefira requisitos testáveis — por exemplo, "o serviço rejeita operações sem autorização por objeto" — a recomendações vagas.

### 8. Revise e mantenha

Apresente o modelo às pessoas responsáveis por arquitetura, desenvolvimento, operações e negócio. Resolva divergências, registre decisões e versão/data. Reabra a análise quando mudarem fluxos, ativos, fornecedor, privilégio, exposição ou requisito regulatório.

## Resultado esperado

Entregue um resumo com objetivo, escopo, diagrama/fluxos, ativos, fronteiras, suposições, cenários priorizados, controles, responsáveis, riscos aceitos e itens não avaliados. Diferencie ameaça hipotética de vulnerabilidade observada. O modelo não prova que o sistema está seguro.

## Limites de responsabilidade

Esta skill é de desenho e priorização preventiva; não executa scans, pentests nem mudanças em sistemas. Se uma ameaça depender de um defeito concreto, encaminhe a análise para `vulnerability-analysis`; qualquer validação ativa depende do escopo e da skill técnica apropriada.
