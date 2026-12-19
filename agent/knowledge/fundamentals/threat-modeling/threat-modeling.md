# Modelagem de ameaças

Este guia ajuda o agente a pensar sobre riscos antes de implementar ou testar um sistema. Modelagem de ameaças é uma forma estruturada de perguntar o que pode dar errado, por que isso importa e quais controles reduzem o risco.

## Quando usar

- Ao desenhar uma aplicação, API, integração ou fluxo com dados sensíveis.
- Antes de uma mudança arquitetural relevante.
- Para revisar limites de confiança, permissões e dependências externas.
- Para ajudar a priorizar riscos sem começar por uma ferramenta de scanner.

## Processo prático

1. **Defina o escopo:** sistema, funcionalidades e fluxos incluídos; registre o que está fora.
2. **Identifique ativos:** dados pessoais, credenciais, dinheiro, disponibilidade e funções administrativas.
3. **Desenhe o fluxo:** usuários, serviços, armazenamento, integrações e fronteiras entre componentes.
4. **Marque limites de confiança:** pontos em que muda a identidade, o nível de privilégio ou a confiança nos dados.
5. **Liste ameaças:** considere quem poderia agir, quais capacidades teria e quais condições precisaria.
6. **Avalie impacto e probabilidade:** use o contexto do negócio e controles existentes.
7. **Escolha tratamentos:** mitigar, evitar, transferir ou aceitar formalmente o risco.
8. **Revise após mudanças:** arquitetura, dados, dependências e ameaças mudam com o tempo.

## Perguntas úteis

- Que dados são valiosos ou sensíveis?
- Quem pode iniciar cada ação e como a identidade é verificada?
- Um usuário pode acessar dados pertencentes a outra pessoa?
- Quais entradas vêm de fontes não confiáveis?
- O que acontece se um serviço externo estiver comprometido ou indisponível?
- Quais operações podem alterar dados, permissões ou configurações?
- Que logs e alertas ajudariam a detectar abuso sem expor informações sensíveis?

## STRIDE como apoio

STRIDE é uma lista para estimular a identificação de ameaças, não uma pontuação automática:

- **Spoofing:** alguém finge ser outro usuário ou serviço.
- **Tampering:** dados ou configurações são alterados sem autorização.
- **Repudiation:** uma ação importante não pode ser atribuída ou auditada.
- **Information disclosure:** dados são expostos a quem não deveria acessá-los.
- **Denial of service:** o sistema ou uma função fica indisponível.
- **Elevation of privilege:** alguém obtém permissões além das necessárias.

Relacione cada ameaça a um fluxo e a um ativo. Não tente encaixar todo risco em uma categoria.

## Registro do resultado

Para cada risco, anote:

- Cenário e ativo afetado.
- Pré-condições e fronteira de confiança envolvida.
- Impacto provável e controles existentes.
- Ação responsável, prazo e risco residual.
- Como será validado o controle.

Não apresente hipóteses como vulnerabilidades confirmadas. Deixe explícitas as suposições e convide a equipe a corrigi-las.

## Construindo um diagrama de fluxo de dados

Use um desenho simples, suficiente para uma conversa:

- **Entidades externas:** usuários, serviços parceiros e administradores.
- **Processos:** aplicações, APIs, jobs e funções serverless.
- **Armazenamentos:** bancos, filas, caches e backups.
- **Fluxos:** direção, protocolo e tipo de dado transferido.
- **Fronteiras:** onde muda a confiança, identidade, rede ou privilégio.

Marque dados sensíveis no fluxo e verifique onde são validados, autorizados, transformados, armazenados e removidos. Não precisa começar por um diagrama perfeito; refine o modelo com os responsáveis pelo sistema.

## Priorização e tratamento

Para cada cenário, estime impacto, condições necessárias, exposição e controles atuais. Registre a incerteza e evite números artificiais quando não há dados. Escolha tratamento — mitigar, evitar, transferir ou aceitar — com responsável, prazo e risco residual.

Revise o modelo após mudanças em identidade, dados, APIs, fornecedores, arquitetura ou fronteiras de rede. Um modelo antigo pode deixar de representar a superfície real.

## Sinais de modelo incompleto

- Nenhum fluxo mostra autenticação ou autorização.
- Dados sensíveis desaparecem do desenho ao entrar em fila, cache ou log.
- Serviços de terceiros aparecem sem proprietário ou fronteira de confiança.
- O cenário considera apenas entrada externa e ignora contas internas comprometidas.
- As ameaças não têm controle, responsável ou decisão registrada.
