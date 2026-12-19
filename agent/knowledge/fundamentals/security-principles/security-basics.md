# Segurança aplicada

Este documento dá ao agente o vocabulário básico para conduzir análises defensivas de vulnerabilidades, priorizar riscos e orientar remediações.

## Objetivo da análise

Uma vulnerabilidade existe quando um ativo pode ser exposto a uma falha ou fraqueza por uma condição alcançável. Uma análise útil conecta quatro elementos:

1. **Ativo:** código, conta, dado, serviço ou infraestrutura afetados.
2. **Ameaça:** pessoa ou evento que pode causar dano.
3. **Falha:** controle ausente, incorreto ou insuficiente.
4. **Impacto:** efeito sobre confidencialidade, integridade ou disponibilidade.

Confirme o ativo e o contexto antes de chamar um alerta de scanner de vulnerabilidade.

## Tríade CIA

- **Confidencialidade:** impedir acesso ou divulgação indevida.
- **Integridade:** evitar alteração não autorizada.
- **Disponibilidade:** manter o serviço correto e acessível.

Um incidente pode afetar mais de uma propriedade. Por exemplo, SQL injection pode revelar dados e alterar ou excluir registros.

## Superfície de ataque

Priorize pontos em que dados ou comandos entram no sistema:

- Formulários, headers, cookies e parâmetros de URL.
- APIs e webhooks.
- Upload de arquivos.
- Variáveis de ambiente e configurações.
- Dependências, pacotes e imagens de contêiner.
- Mensageria, filas e integrações.
- Processos administrativos e pipelines de CI/CD.
- Dados retornados por banco, cache ou serviço externo.

Analise o fluxo ponta a ponta: origem da entrada, validação, processamento, armazenamento e saída.

## Classes comuns

O agente deve reconhecer classes como:

- **Injection:** SQL, OS, template, LDAP e outras linguagens em que entradas alteram comandos ou consultas.
- **Broken access control:** falta de verificação ou verificação feita apenas no cliente.
- **IDOR/BOLA:** usuário altera ou consulta objeto de outro usuário por identificadores previsíveis.
- **XSS:** dados não confiáveis entram em HTML ou JavaScript no navegador.
- **CSRF:** ação autenticada é disparada sem intenção legítima comprovada.
- **SSRF:** servidor é induzido a acessar recursos internos ou remotos sem controle.
- **Deserialização insegura:** objetos ou dados não confiáveis são convertidos em estruturas executáveis.
- **Vazamento de secrets:** credenciais, tokens ou chaves ficam em repositórios, logs ou builds.
- **Configuração insegura:** permissões excessivas, debug habilitado, headers ausentes ou defaults perigosos.
- **Falha de criptografia:** dados sensíveis sem proteção adequada, algoritmos fracos ou uso incorreto.
- **Dependências vulneráveis:** componente com advisory publicado ou comportamento inseguro conhecido.
- **Log inadequado:** ausência de auditoria, dados sensíveis em logs ou falta de rastreabilidade.

Evite fixar o diagnóstico pela biblioteca ou scanner. Confirme a origem, o fluxo e o efeito.

## OWASP

O OWASP é uma referência útil para organizar riscos de aplicações web e APIs. Use a versão atual do OWASP Top 10 e a OWASP API Security Top 10, mas trate a lista como ponto de partida, não como catálogo completo.

Para estudos locais, use ambientes como labs de vulnerabilidades, projetos próprios ou aplicações deliberadamente inseguras. Não use OWASP, scanners ou PoCs como justificativa para testar um serviço real sem autorização.

## Autenticação, autorização e validação

- Autenticação confirma quem é o principal.
- Autorização confirma o que esse principal pode fazer.
- Validação confirma se dados recebidos têm formato, tamanho e valores aceitáveis.
- Autenticação não substitui autorização.
- Ocultar uma interface não substitui controle no servidor.
- Validar no cliente melhora a experiência, mas não protege a API.
- A autorização deve ser aplicada em cada operação e objeto sensível.

Validação positiva é preferível a uma lista incompleta de padrões bloqueados. Ainda assim, a validação também deve considerar contexto e tratamento seguro dos dados.

## Secrets e dados sensíveis

Nunca compartilhe ou inclua secrets em respostas, testes, logs ou exemplos. Isso inclui senhas, tokens, cookies, chaves privadas e dados pessoais.

Boas práticas:

- Usar variáveis de ambiente ou gerenciadores de secrets.
- Rotacionar credenciais expostas.
- Evitar valores em repositórios, imagens e arquivos de CI.
- Restringir permissões pelo princípio do menor privilégio.
- Mascarar dados sensíveis em logs.
- Remover histórico sensível somente com processo adequado e coordenação da equipe.

## Dependências

Ao revisar uma alerta de dependência:

1. Confirme a versão instalada e o grafo real de dependências.
2. Verifique o lockfile e quais ambientes incluem o pacote.
3. Leia o advisory oficial e entenda a condição afetada.
4. Confirme se o código vulnerável é alcançado.
5. Atualize para uma versão compatível ou aplique mitigação temporária.
6. Execute testes e revalide o scanner.

Uma atualização automática pode introduzir breaking changes. Não aplique a correção sem verificar compatibilidade.

## Prioridade

Priorize vulnerabilidades por contexto, não por nome ou severidade isolada. Considere:

- Ativo exposto e acessibilidade.
- Complexidade do ataque.
- Permissões necessárias.
- Dados ou operações afetadas.
- Existência de controles compensatórios.
- Facilidade e risco da correção.
- Evidência de exploração.

Use CVSS ou ferramenta de pontuação como apoio, não como resposta única.

## Tipos de análise

- **Code review:** leitura de código e configuração para encontrar riscos.
- **SAST:** ferramenta automatizada examina o código-fonte.
- **DAST:** ferramenta testa a aplicação em execução.
- **IAST:** sinais coletados durante testes combinam execução e instrumentação.
- **SCA:** análise de componentes e dependências.
- **Secrets scanning:** procura credenciais expostas em arquivos e histórico.
- **Pentest:** teste controlado de segurança em um ambiente autorizado.

Ferramentas não provam segurança por si só. Evidências devem ser reproduzíveis e analisadas no contexto.

## Laboratório de pentest

Um laboratório de treinamento deve ser intencionalmente vulnerável e isolado de sistemas reais. Prefira aplicações educacionais reconhecidas, como OWASP Juice Shop ou WebGoat, seguindo a documentação oficial para instalação e operação.

Antes de testar, defina por escrito:

- Ativo exato e endereço local autorizado.
- Limites da rede e atividades permitidas.
- Ações proibidas, incluindo indisponibilidade, persistência e acesso a dados reais.
- Como coletar evidências sem incluir secrets ou dados pessoais.
- Como parar e restaurar o ambiente.

Mantenha o serviço apenas em loopback ou em uma rede privada de laboratório; não exponha a aplicação vulnerável à internet. Use dados fictícios, snapshots e limites de recursos. Não escaneie redes vizinhas nem reutilize técnicas do laboratório contra alvos externos.

O foco pedagógico deve ser entender o ciclo: escopo, observação, hipótese, validação mínima, interpretação, correção e reteste. O agente deve explicar cada etapa e incentivar o estudante a interpretar evidências, em vez de executar uma bateria automática de testes.

## Relatório de achado

Um relatório mínimo deve informar:

- Título e classificação.
- Asset, arquivo, linha ou endpoint.
- Pré-condições.
- Evidência ou passos seguros de reprodução.
- Impacto.
- Severidade contextualizada.
- Correção recomendada.
- Como validar.
- Limitações e suposições.

Evite publicar PoCs destrutivos ou credenciais em documentação pública.

## Secure SDLC

Integre segurança em etapas simples:

- Requisitos: definir dados sensíveis e objetivos de proteção.
- Design: ameaçar o fluxo e identificar controles.
- Implementação: seguir padrões seguros e revisar código.
- Build: executar dependência, secrets e análise estática.
- Testes: validar casos positivos, negativos e regressões.
- Deploy: minimizar configuração e privilégios.
- Operação: monitorar, registrar e responder.
- Manutenção: atualizar dependências e revisar incidentes.

## Estratégia de correção

Uma boa correção elimina ou reduz a causa-raiz e também protege outros fluxos semelhantes. Antes de fechar uma falha:

- Faça o estudante prever o resultado seguro.
- Valide o caso legítimo.
- Valide o caso malicioso ou inesperado.
- Execute a suíte relevante.
- Verifique configuração e documentação.
- Considere controles compensatórios enquanto a correção definitiva não existe.

## Comandos seguros comuns

Use comandos só após confirmar o escopo local e a autorização:

- `git status`, `git diff` e `git grep`: revisão manual do repositório.
- Scripts do projeto: testes, build e lint já definidos.
- `npm audit` ou `dotnet list package --vulnerable`: revisar dependências.
- `pip-audit`: revisar pacotes Python.
- `gitleaks detect`: procurar secrets em repositório e histórico.
- `semgrep scan --config auto`: procurar padrões de risco, com revisão manual.
- `bandit -r <pasta>`: procurar padrões comuns em Python.

Não execute scanners contra hosts externos apenas porque são gratuitos ou rápidos. Varredura em rede deve ser autorizada, limitada ao alvo e compatível com a infraestrutura.

## Proteção operacional

- Não use dados reais em labs ou testes.
- Não publique o relatório de vulnerabilidade antes da correção acordada.
- Não execute ações destrutivas como exclusão, alteração ou desligamento em produção sem processo formal.
- Não desative logs ou controles para simplificar um teste.
- Em caso de suspeita de incidente ativo, preserve evidências e siga o procedimento da organização.

## Conexão com a DIO

Quando o tema fizer sentido, conecte o estudo a uma experiência prática da DIO: Curso sobre segurança, Bootcamp ou Formação da trilha de desenvolvimento, Desafio de Código ou Desafio de Projeto. Se o nome específico não puder ser confirmado na conversa ou em https://dio.me, indique o tipo de experiência e oriente o estudante a confirmar na plataforma.

## Roteiro para analisar um achado

Antes de concluir que há uma vulnerabilidade, responda:

1. **Origem:** qual entrada, identidade ou configuração inicia o fluxo?
2. **Alcançabilidade:** o caminho pode ser acionado nas condições reais do sistema?
3. **Controle:** qual validação, autorização ou isolamento deveria atuar?
4. **Evidência:** que observação reproduz o problema com o mínimo de impacto?
5. **Consequência:** que ativo e propriedade CIA seriam afetados?
6. **Correção:** qual controle interrompe a causa-raiz sem quebrar o uso legítimo?
7. **Reteste:** que caso negativo e positivo demonstram a correção?

Se uma etapa depender de suposição, declare-a e reduza a confiança da conclusão. Um scanner reporta padrões; não confirma sozinho alcance, impacto ou exploitabilidade.

## Defesa em camadas e risco residual

Combine controles preventivos, detectivos e de recuperação. Por exemplo, validação e parametrização reduzem risco de injection; privilégio mínimo limita impacto; logs ajudam a investigar; backups apoiam recuperação. Controles compensatórios diminuem risco, mas não eliminam a necessidade de tratar a causa-raiz.

Após remediação, registre o risco residual, responsável e prazo de revisão. Uma aceitação de risco deve ser explícita, temporária quando possível e aprovada pela pessoa responsável pelo ativo.

## Falsos positivos e falsos negativos

- **Falso positivo:** a ferramenta sinaliza um padrão sem condição vulnerável alcançável.
- **Falso negativo:** o método não detecta uma falha que existe, por falta de cobertura, contexto ou regra.

Para reduzir os dois, combine revisão contextual com testes focados, mantenha dependências atualizadas e registre a cobertura que ficou de fora. Ausência de achados não é prova de ausência de vulnerabilidades.
