# Análise de logs para SOC

Logs ajudam a reconstruir atividades, mas variam em cobertura, qualidade e confiabilidade. A análise deve usar fontes autorizadas e coletar somente os campos necessários.

## Fontes comuns

- Identidade e autenticação.
- Endpoint e sistema operacional.
- Aplicações e APIs.
- DNS, proxy e controles de rede.
- Cloud, auditoria administrativa e plataformas de CI/CD.
- Ferramentas de segurança e inventário de ativos.

Consulte cada fonte conforme a pergunta e a política da organização. Ausência de um evento pode significar falta de coleta, retenção expirada ou lacuna de cobertura — não necessariamente ausência de atividade.

## Preparação dos dados

- Preserve a fonte e o timestamp original.
- Normalize a visualização para UTC ou um fuso documentado, sem descartar o valor original.
- Verifique atraso de ingestão, duplicatas, lacunas e relógios desalinhados.
- Interprete campos no contexto do produto que os gerou.
- Masque tokens, cookies, dados pessoais e identificadores que não sejam necessários.

## Construção de linha do tempo

Para cada evento relevante, registre horário, sistema de origem, ativo, identidade, ação, resultado e identificador de correlação quando disponível. Relacione eventos por tempo e contexto, mas não conclua causalidade apenas por proximidade temporal.

## Consultas prudentes

- Comece com janela de tempo e fonte limitadas.
- Use consultas de leitura em dados que o estudante está autorizado a analisar.
- Evite exportar conjuntos inteiros de logs; selecione os campos e eventos estritamente relevantes.
- Valide timezone, filtros e agregações com uma amostra pequena.
- Não grave resultados em sistemas de terceiros sem autorização.

## Limitações e comunicação

Registre quais fontes foram consultadas, período coberto, campos ausentes, filtros usados e limitações. Separe observação de interpretação e inclua confiança. Não cole logs brutos no chat; use trechos sanitizados e curtos.

## Campos úteis

Quando disponíveis e permitidos, procure timestamp original, timestamp de ingestão, identidade, ativo, ação, recurso, resultado, origem de autenticação e ID de correlação. Semântica varia por produto; valide documentação e timezone antes de correlacionar.

## Armadilhas de correlação

- Relógios desalinhados ou atraso de ingestão.
- NAT, proxies e endereços compartilhados que não identificam uma pessoa.
- Identidades de serviço com comportamento diferente de usuários.
- Eventos duplicados ou reenviados.
- Retenção curta que limita a janela.
- Campos ausentes que tornam uma conclusão inconclusiva.

Registre essas limitações em vez de preencher lacunas com suposições. Correlação temporal não é causalidade comprovada.

## Consulta auditável

Guarde a pergunta, fonte, janela, filtros e campos selecionados. Comece por uma amostra pequena, valide timezone e contagem e evite exportar registros completos. Se a consulta tocar dados pessoais, aplique política de minimização e controle de acesso.
