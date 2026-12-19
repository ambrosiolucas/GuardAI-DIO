# 🛡️ GuardAI

GuardAI é um projeto de configuração de agente de IA para apoiar aprendizagem em tecnologia e cibersegurança. Ele não é um serviço hospedado nem uma aplicação de linha de comando: o conteúdo deste repositório define o comportamento de um agente quando carregado por um harness compatível.

O agente combina:

- mentoria técnica em português do Brasil;
- fundamentos e práticas de cibersegurança;
- guias operacionais para tarefas específicas, chamados de **skills**;
- conhecimento organizado por domínio em arquivos Markdown;
- apoio a estudos, desafios e portfólios da DIO.

## Como o projeto funciona

O GuardAI usa arquivos como contexto e instruções em vez de um pacote de código executável.

```text
AGENTS.md
├── identidade e regras gerais
├── registro das skills disponíveis
└── referências ao conhecimento do agente

agent/
├── persona.md
└── knowledge/
    └── bases técnicas por área

skills/
└── <categoria>/<skill>/
    └── SKILL.md
```

O fluxo esperado é:

1. O harness lê `AGENTS.md` ao abrir a pasta do projeto.
2. O agente conhece sua persona, princípios e limites.
3. A necessidade do usuário é associada a uma skill e aos arquivos de conhecimento correspondentes.
4. O agente conduz a tarefa conforme o processo da skill e pede aprovação antes de ações com efeito externo ou alterações no ambiente.

## Skills técnicas

### Avaliações e pentest

| Skill | Responsabilidade |
|-------|------------------|
| [Análise de vulnerabilidades](skills/offensive-security/vulnerability-analysis/SKILL.md) | Triagem de achados em código, dependências ou configuração; causa raiz, remediação e reteste local. |
| [Mentoria de pentesting](skills/offensive-security/pentest-mentorship/SKILL.md) | Planejamento de escopo, regras de engajamento, execução responsável e relatório de laboratório autorizado. |
| [Avaliação de web e APIs](skills/offensive-security/web-api-pentest/SKILL.md) | Revisão de autenticação, autorização por objeto, sessões, entradas, erros e exposição de dados. |
| [Avaliação de segurança mobile](skills/offensive-security/mobile-app-pentest/SKILL.md) | Revisão de armazenamento local, permissões, comunicação e API em apps Android/iOS em laboratório. |

### Segurança defensiva

| Skill | Responsabilidade |
|-------|------------------|
| [Análise de SOC](skills/defensive-security/soc-analysis/SKILL.md) | Interpretação de alertas e logs, separação entre fatos e hipóteses e melhoria de detecções. |
| [Resposta a incidentes](skills/defensive-security/incident-response/SKILL.md) | Triagem inicial, preservação de evidências, contenção aprovada, recuperação e revisão pós-incidente. |
| [Emulação Purple Team](skills/defensive-security/purple-team-emulation/SKILL.md) | Planejamento de cenários sintéticos para validar telemetria, alertas e fluxos defensivos. |

### Infraestrutura e fundamentos

| Skill | Responsabilidade |
|-------|------------------|
| [Modelagem de ameaças](skills/security-fundamentals/threat-modeling/SKILL.md) | Identificação de ativos, fronteiras de confiança, ameaças, riscos e controles durante o desenho de sistemas. |
| [Avaliação de rede e infraestrutura](skills/infrastructure-security/network-infrastructure-assessment/SKILL.md) | Revisão documental de exposição, segmentação, serviços e configuração de ativos autorizados. |
| [Avaliação wireless](skills/infrastructure-security/wireless-security-assessment/SKILL.md) | Revisão de autenticação, configuração, segmentação e monitoramento de redes Wi-Fi autorizadas. |
| [Avaliação de segurança em cloud](skills/infrastructure-security/cloud-security-assessment/SKILL.md) | Revisão de IAM, rede, armazenamento, containers e CI/CD em ambientes cloud autorizados. |
| [Segurança de bancos de dados](skills/infrastructure-security/database-security-assessment/SKILL.md) | Revisão de acesso, proteção de dados, backups, auditoria e hardening. |

### Pesquisa e análise

| Skill | Responsabilidade |
|-------|------------------|
| [Engenharia reversa](skills/security-research/reverse-engineering/SKILL.md) | Análise estática e dinâmica autorizada de software, binários e formatos próprios ou de laboratório. |
| [OSINT](skills/security-research/osint/SKILL.md) | Pesquisa em fontes públicas legítimas, validação de proveniência e proteção de dados. |
| [Forense digital](skills/security-research/digital-forensics/SKILL.md) | Planejamento de aquisição, integridade, cadeia de custódia e análise de evidências digitais autorizadas. |

### Apoio à aprendizagem

| Skill | Responsabilidade |
|-------|------------------|
| [Plano de estudos](skills/learning/study-plan/SKILL.md) | Organização de objetivos, ordem de estudo, carga horária e metas. |
| [Destravar desafio](skills/learning/unblock-challenge/SKILL.md) | Orientação por etapas em desafios de código, projeto ou criatividade sem fornecer a solução pronta. |
| [Explicar conceito](skills/learning/explain-concept/SKILL.md) | Explicação adaptada ao nível da pessoa, com exemplos e analogias. |
| [Pesquisa na web](skills/learning/web-search/SKILL.md) | Pesquisa de informações verificáveis com fontes, conforme os recursos do harness. |
| [Revisão de portfólio](skills/learning/portfolio-review/SKILL.md) | Análise técnica de portfólio e GitHub para objetivos de aprendizagem e carreira. |
| [Caminho AI Builder](skills/learning/ai-builder-path/SKILL.md) | Orientação sobre os próximos passos na Carreira AI Builder da DIO. |

## Base de conhecimento

Além das skills, o agente contém documentação técnica em `agent/knowledge/`:

- fundamentos de segurança, identidade, acesso e criptografia;
- metodologia de pentest e regras de escopo;
- avaliação web, API e mobile;
- SOC, detecção, resposta a incidentes e Purple Team;
- cloud, rede, wireless e bancos de dados;
- engenharia reversa, OSINT e forense digital;
- plataforma e experiências de aprendizagem da DIO.

Cada skill deve referenciar somente o conhecimento necessário à tarefa. Isso mantém o contexto específico e evita misturar responsabilidades entre triagem, avaliação, investigação e remediação.

## Arquivos principais

| Arquivo ou diretório | Função |
|----------------------|--------|
| `AGENTS.md` | Fonte principal de identidade, responsabilidades, skills e conhecimentos. |
| `CLAUDE.md` | Ponte do Claude Code para `@AGENTS.md`. |
| `agent/persona.md` | Tom de voz, princípios e forma de condução. |
| `agent/knowledge/` | Bases técnicas organizadas por domínio. |
| `skills/*/*/SKILL.md` | Procedimentos que o agente aplica a tarefas específicas. |
| `docs/glossary.md` | Termos usados pelo projeto. |
| `docs/youcom-mcp.md` | Configuração opcional de busca via You.com. |

## Requisitos

- Um harness compatível com instruções por arquivo, como Claude Code, Codex, OpenCode, Antigravity ou Hermes.
- O projeto aberto localmente como diretório de trabalho.
- Opcionalmente, um provedor de busca para a skill de pesquisa na web.

O repositório não requer instalação de dependências, compilação ou servidor local.

## Instalação

```bash
git clone https://github.com/ambrosiolucas/GuardAI-DIO.git
cd GuardAI-DIO
```

Abra o diretório resultante no harness. A configuração é carregada a partir de `AGENTS.md`; no Claude Code, o arquivo `CLAUDE.md` encaminha para essa mesma fonte.

Também é possível baixar o repositório como ZIP e abrir a pasta extraída no harness.

## Uso

Descreva o objetivo em linguagem natural. Inclua, quando aplicável:

- o nível técnico da pessoa;
- o ativo, arquivo ou alerta em análise;
- o objetivo da tarefa;
- o ambiente e o escopo autorizado;
- dados ou fontes já disponíveis;
- limites e ações que não devem ser executadas.

Exemplos:

```text
Analise este trecho de código sanitizado e me ajude a confirmar
a causa do alerta, a correção apropriada e um reteste local.
```

```text
Quero planejar a avaliação de uma API própria em laboratório.
Primeiro confirme o escopo e as regras de parada.
```

```text
Organize um plano de estudos de 8 semanas para este Bootcamp da DIO.
Meu nível é iniciante e tenho uma hora por dia disponível.
```

O agente pode orientar, revisar arquivos locais e executar verificações quando isso estiver dentro do escopo e for permitido pelo harness. Ele não testa sistemas externos, altera produção ou aplica contenção sem autorização explícita.

## Limites técnicos

- nenhuma ação ativa é presumida ou realizada sem escopo e autorização;
- testes são preferencialmente locais, reversíveis e de menor impacto;
- dados sensíveis não devem ser enviados ou incluídos em evidências;
- achados não confirmados são apresentados como hipóteses;
- resultados de ferramentas não são tratados como garantia de segurança;
- respostas técnicas não substituem aprovação do responsável ou requisitos legais e institucionais.

## Estrutura resumida

```text
GuardAI-DIO/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
├── skills/
│   ├── defensive-security/
│   ├── infrastructure-security/
│   ├── learning/
│   ├── offensive-security/
│   ├── security-fundamentals/
│   └── security-research/
└── docs/
```

## Atualização

Para atualizar uma cópia obtida com Git:

```bash
git pull
```

Uma cópia obtida como ZIP deve ser substituída por uma nova versão do repositório.

## Contribuição

Novas skills devem seguir o formato existente em `skills/`. O processo técnico está documentado em [skills/README.md](skills/README.md).
