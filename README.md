# 🛡️ GuardAI

> Seu mentor de cibersegurança responsável e tecnologia, com apoio à aprendizagem na [DIO](https://dio.me).

O **GuardAI** ajuda você a aprender e agir em cibersegurança com responsabilidade: modelar ameaças, avaliar ambientes autorizados, analisar evidências e fortalecer sistemas. As skills de aprendizagem da DIO também continuam disponíveis para apoiar seus estudos, desafios e carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o GuardAI funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o GuardAI e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o GuardAI, seu mentor de cibersegurança e tecnologia.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/learning/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/learning/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/learning/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/learning/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/learning/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/learning/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/offensive-security/vulnerability-analysis/SKILL.md) | Analisa achados em código, dependências e configuração e orienta correção e reteste local | "Me ajuda a entender e corrigir este alerta do Semgrep no meu código?" |
| [Mentoria de pentesting](skills/offensive-security/pentest-mentorship/SKILL.md) | Ensina metodologia, escopo e condução responsável de pentests em laboratório ou escopo autorizado | "Quero aprender a planejar um pentest seguro no meu laboratório local." |
| [Modelagem de ameaças](skills/security-fundamentals/threat-modeling/SKILL.md) | Identifica e prioriza ameaças durante o desenho ou mudança de um sistema | "Quero modelar ameaças para esta nova API." |
| [Engenharia reversa](skills/security-research/reverse-engineering/SKILL.md) | Ajuda a entender software próprio ou autorizado para aprendizado, compatibilidade e análise defensiva | "Como começo a analisar este binário que eu compilei?" |
| [OSINT](skills/security-research/osint/SKILL.md) | Pesquisa e avalia fontes públicas para contexto defensivo, com validação e proteção de dados | "Quero verificar informações públicas sobre a segurança da minha organização." |
| [Análise de SOC](skills/defensive-security/soc-analysis/SKILL.md) | Ajuda a entender alertas e logs autorizados e a melhorar detecções defensivas | "Me ajuda a analisar este alerta com os logs sanitizados?" |
| [Resposta a incidentes](skills/defensive-security/incident-response/SKILL.md) | Organiza triagem, preservação de evidências, contenção aprovada e recuperação | "Suspeito de um incidente; me ajuda a organizar os próximos passos?" |
| [Forense digital](skills/security-research/digital-forensics/SKILL.md) | Orienta preservação, aquisição autorizada e análise documentada de evidências digitais | "Preciso planejar a análise forense autorizada desta imagem de disco." |
| [Avaliação de rede e infraestrutura](skills/infrastructure-security/network-infrastructure-assessment/SKILL.md) | Revisa exposição, segmentação e configurações em ativos próprios ou autorizados | "Me ajude a revisar a segmentação deste laboratório de rede." |
| [Avaliação de segurança wireless](skills/infrastructure-security/wireless-security-assessment/SKILL.md) | Revisa configuração Wi-Fi, autenticação, segmentação e monitoramento em redes autorizadas | "Quero revisar a configuração do Wi-Fi do meu laboratório." |
| [Avaliação de segurança em cloud](skills/infrastructure-security/cloud-security-assessment/SKILL.md) | Orienta revisão de IAM, rede, armazenamento, containers e CI/CD em cloud | "Quero revisar a configuração cloud deste projeto sem alterar recursos." |
| [Avaliação de web e APIs](skills/offensive-security/web-api-pentest/SKILL.md) | Avalia tecnicamente controles e fluxos web/API com escopo autorizado e dados de teste | "Quero avaliar os controles de autorização desta API de laboratório." |
| [Avaliação de segurança mobile](skills/offensive-security/mobile-app-pentest/SKILL.md) | Revisa armazenamento, permissões e comunicação de apps próprios em laboratório | "Me ajude a avaliar meu app Android no emulador." |
| [Emulação Purple Team](skills/defensive-security/purple-team-emulation/SKILL.md) | Planeja simulações defensivas para validar telemetria e detecções | "Quero testar uma detecção com um cenário sintético aprovado." |
| [Segurança de bancos de dados](skills/infrastructure-security/database-security-assessment/SKILL.md) | Revisa acesso, proteção de dados, auditoria e configuração de bancos próprios/autorizados | "Quero revisar a segurança deste banco sem acessar dados reais." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**🛡️ Análise de vulnerabilidades**

```
Quero analisar uma vulnerabilidade específica no meu projeto.
- Código/configuração ou alerta: [trecho, arquivo ou descrição sanitizada]
- Componente e versão: [contexto relevante]
- Objetivo: [confirmar o achado, entender a causa, corrigir ou validar]
- Meu nível: [iniciante, intermediário, avançado]
Analise primeiro os materiais locais e explique cada comando; não teste alvos externos.
```

**🧪 Mentoria de pentesting**

```
Quero aprender pentesting de forma guiada.
- Meu nível: [iniciante, intermediário, avançado]
- Laboratório ou alvo autorizado: [aplicação local ou escopo documentado]
- O que quero aprender: [ex: mapear controles, entender um achado, escrever um relatório]
Comece confirmando o escopo e explique cada etapa antes de qualquer teste ativo.
```

**🧭 Modelagem de ameaças**

```
Quero modelar ameaças para um sistema ou mudança.
- Sistema/feature: [descrição ou diagrama sanitizado]
- Ativos e dados importantes: [o que precisa ser protegido]
- Usuários, integrações e ambientes: [contexto conhecido]
- Decisão que quero apoiar: [ex: requisitos, arquitetura ou priorização]
Ajude a registrar suposições, fronteiras de confiança, cenários e controles sem tratar hipóteses como vulnerabilidades confirmadas.
```

**🔬 Engenharia reversa**

```
Quero entender como funciona um programa ou arquivo que posso analisar.
- Artefato e origem: [meu binário, código ou formato de arquivo]
- Objetivo: [depuração, compatibilidade, aprendizado ou triagem defensiva]
- Meu nível: [iniciante, intermediário, avançado]
Comece pela análise estática, explique as hipóteses e confirme comigo antes de executar o artefato.
```

**🌐 OSINT**

```
Quero pesquisar informações públicas para uma análise defensiva.
- Organização/tema: [minha organização ou assunto público, sem dados pessoais]
- Pergunta: [o que preciso verificar]
- Período e limites: [escopo e exclusões]
Use fontes públicas legítimas, registre proveniência e incerteza e não faça investigação de pessoas privadas nem testes ativos.
```

**📊 Análise de SOC**

```
Quero entender um alerta de segurança.
- Alerta e logs: [cole somente trechos autorizados e sem dados sensíveis]
- Ativo e horário: [contexto, incluindo fuso]
- O que já verifiquei: [passos e resultados]
Ajude a separar fatos de hipóteses e não execute contenção.
```

**🚨 Resposta a incidentes**

```
Preciso organizar a resposta a um possível incidente.
- O que observei: [resumo sem credenciais, tokens ou dados pessoais]
- Quando e quais ativos: [horário, fuso e sistemas possivelmente afetados]
- Responsável/canal interno acionado: [se aplicável]
Ajude com triagem e preservação; não altere sistemas sem minha autorização e aprovação do responsável.
```

**🔎 Forense digital**

```
Preciso planejar ou revisar uma análise forense digital autorizada.
- Pergunta investigativa: [o que precisa ser esclarecido]
- Fonte e proprietário: [dispositivo, conta, imagem ou logs; sem conteúdo sensível]
- Autoridade e responsável: [aprovação/custodiante]
- Restrições: [escopo, retenção, privacidade ou processo legal]
Ajude a preservar integridade e documentar a cadeia de custódia; não adquira nem altere evidências por conta própria.
```

**🌐 Avaliação de rede e infraestrutura**

```
Quero revisar a segurança de uma rede de laboratório minha.
- Escopo e ativos: [liste somente os ativos autorizados]
- Objetivo: [segmentação, exposição ou configuração]
- Restrições: [janela, limites e ações proibidas]
Comece pela documentação e peça aprovação antes de qualquer teste ativo.
```

**📶 Avaliação de segurança wireless**

```
Quero revisar a segurança Wi-Fi de um ambiente meu/autorizado.
- Local e escopo: [SSIDs/APs/controladora e limites físicos autorizados]
- Objetivo: [autenticação, configuração, segmentação ou monitoramento]
- Fontes disponíveis: [configuração, inventário ou logs sanitizados]
Comece por revisão documental e não faça captura, interferência ou teste ativo sem aprovação específica.
```

**☁️ Avaliação de segurança em cloud**

```
Quero revisar a postura de segurança deste ambiente cloud autorizado.
- Provedor e ambiente: [contexto, sem enviar credenciais]
- Objetivo: [IAM, rede, storage, containers ou CI/CD]
- Escopo: [conta/projeto e exclusões]
Prefira leitura de configurações e não aplique mudanças.
```

**🕸️ Avaliação de web e APIs**

```
Quero avaliar uma aplicação web ou API própria/em laboratório.
- Alvo e ambiente: [local ou staging autorizado]
- Objetivo: [autorização, sessões, validação ou exposição de dados]
- Contas de teste: [descreva sem incluir senhas ou tokens]
Confirme o escopo e use somente dados sintéticos.
```

**📱 Avaliação de segurança mobile**

```
Quero revisar a segurança do meu aplicativo mobile.
- Plataforma e build: [Android/iOS e versão de teste]
- Ambiente: [emulador ou dispositivo dedicado]
- Objetivo: [armazenamento, permissões ou comunicação com API]
Use dados fictícios e confirme comigo antes de executar o app ou comandos.
```

**🟣 Emulação Purple Team**

```
Quero planejar um exercício Purple Team seguro.
- Objetivo defensivo: [detecção ou fluxo de triagem a validar]
- Ambiente e responsável: [laboratório/ambiente autorizado e aprovador]
- Preferência: [tabletop ou evento sintético]
Defina escopo e critérios de parada; não use malware nem oculte o exercício do SOC.
```

**🗄️ Segurança de bancos de dados**

```
Quero revisar a segurança de um banco de dados meu/autorizado.
- Engine e ambiente: [ex: PostgreSQL em staging]
- Objetivo: [acesso, proteção de dados, backup, auditoria ou configuração]
- Escopo e fontes: [configuração sanitizada ou acesso de leitura aprovado]
Não exiba registros nem credenciais; peça aprovação antes de comandos ou alterações.
```

---

## 🔄 Mantenha o GuardAI atualizado

O GuardAI evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/
│       ├── dio/
│       ├── offensive-security/
│       │   ├── methodology/
│       │   ├── web/
│       │   ├── mobile/
│       │   └── vulnerability/
│       ├── defensive-security/
│       │   ├── soc/
│       │   ├── detection-engineering/
│       │   ├── incident-response/
│       │   └── purple-team/
│       ├── security-research/
│       │   ├── reverse-engineering/
│       │   ├── osint/
│       │   └── forensics/
│       ├── infrastructure-security/
│       │   ├── cloud/
│       │   ├── network/
│       │   │   └── wireless/
│       │   └── database/
│       └── fundamentals/
│           ├── threat-modeling/
│           ├── cryptography/
│           └── security-principles/
├── skills/
│   ├── README.md
│   ├── offensive-security/
│   │   ├── pentest-mentorship/
│   │   ├── vulnerability-analysis/
│   │   ├── web-api-pentest/
│   │   └── mobile-app-pentest/
│   ├── defensive-security/
│   │   ├── soc-analysis/
│   │   ├── incident-response/
│   │   └── purple-team-emulation/
│   ├── security-research/
│   │   ├── reverse-engineering/
│   │   ├── osint/
│   │   └── digital-forensics/
│   ├── infrastructure-security/
│   │   ├── cloud-security-assessment/
│   │   ├── network-infrastructure-assessment/
│   │   ├── wireless-security-assessment/
│   │   └── database-security-assessment/
│   ├── security-fundamentals/
│   │   └── threat-modeling/
│   └── learning/
│       ├── ai-builder-path/
│       ├── explain-concept/
│       ├── portfolio-review/
│       ├── study-plan/
│       ├── unblock-challenge/
│       └── web-search/
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O GuardAI combina mentoria de cibersegurança com as experiências de aprendizagem da DIO. A ideia é ajudar você a compreender riscos, praticar com responsabilidade e seguir aprendendo com autonomia.

Bons estudos, e vem com a gente. 🚀
