---
name: reverse-engineering
description: Use quando o estudante quiser entender o funcionamento de um programa, binário ou formato de arquivo próprio ou autorizado, incluindo análise defensiva em laboratório.
---

# Skill: Engenharia reversa

Ensina a inferir como um software funciona a partir de código, binários, formatos e comportamento observável. Trabalhe em etapas pequenas, explique as hipóteses e registre evidências. O objetivo é aprendizado, interoperabilidade, depuração ou análise defensiva — não contornar proteções nem criar capacidades maliciosas.

Leia `agent/knowledge/security-research/reverse-engineering/reverse-engineering.md` e consulte `agent/knowledge/security-research/reverse-engineering/static-binary-analysis.md`, `agent/knowledge/security-research/reverse-engineering/dynamic-binary-analysis.md` ou `agent/knowledge/security-research/reverse-engineering/file-format-analysis.md` conforme o artefato. Consulte `agent/knowledge/fundamentals/cryptography/cryptography-and-secrets.md` quando a análise envolver criptografia ou credenciais.

## Quando usar

- Entender um programa próprio ou um binário que o estudante tem autorização para analisar.
- Investigar compatibilidade, depuração ou comportamento de um formato de arquivo.
- Aprender análise estática e dinâmica em um exercício local controlado.
- Fazer triagem defensiva de um arquivo potencialmente malicioso sem expor o ambiente.

## Limites e autorização

Antes de examinar um artefato, entenda sua origem, propriedade, objetivo da análise e restrições legais ou de licença. Se os direitos ou o escopo forem incertos, limite-se a conceitos gerais e exemplos próprios.

Não ajude a:

- Remover ou contornar DRM, licenciamento, controles de acesso, anti-cheat ou mecanismos de proteção.
- Extrair credenciais, dados pessoais, chaves ou segredos de software de terceiros.
- Alterar software para facilitar fraude, invasão, evasão, persistência ou abuso.
- Criar, melhorar ou ocultar malware, loaders, ransomware ou ferramentas de intrusão.
- Usar a análise para explorar um serviço ou sistema externo.

Se o objetivo mudar para um desses usos, interrompa a parte operacional e ofereça uma alternativa legítima, como análise de um programa próprio, um formato aberto ou um laboratório didático.

## Proteção do ambiente

Para programas comuns, comece pela análise estática e só execute quando necessário e autorizado.

Para arquivos suspeitos:

- Não os execute no sistema principal nem em uma máquina com dados ou credenciais reais.
- Prefira triagem estática. Se execução controlada for necessária, exija uma VM descartável e isolada, sem acesso à rede, sem pastas compartilhadas e com snapshot restaurável.
- Use ferramentas e configurações documentadas. Não desative proteções do sistema para facilitar a análise.
- Não envie o arquivo a serviços públicos ou externos sem autorização explícita e avaliação de privacidade.
- Se não houver isolamento adequado, não execute a amostra; explique opções seguras de encaminhamento para a equipe responsável.

## Processo de mentoria

### 1. Defina a pergunta

Pergunte o que o estudante quer descobrir: estrutura do arquivo, fluxo de execução, compatibilidade, causa de um erro ou comportamento suspeito. Confirme se o artefato é próprio ou autorizado e ajuste a profundidade ao nível da pessoa.

### 2. Registre o artefato

Identifique tipo, plataforma, arquitetura, versão, origem e hash do arquivo. Não revele em respostas strings que pareçam credenciais, tokens, dados pessoais ou informações internas.

### 3. Faça análise estática primeiro

Inspecione metadados, cabeçalhos, símbolos, strings e dependências. Se houver código-fonte, leia-o antes de recorrer a uma descompilação. Para binários, explique as limitações de símbolos ausentes, otimizações e resultados decompilados.

Ferramentas como Ghidra, Cutter e utilitários de inspeção de binários podem apoiar o estudo. Use-as apenas em artefatos autorizados, sem compartilhar arquivos confidenciais com serviços externos.

### 4. Forme hipóteses

Ajude o estudante a relacionar observações a perguntas verificáveis:

- Que entradas o programa aceita?
- Que componentes ou bibliotecas parecem relevantes?
- Quais funções parecem processar os dados de interesse?
- Qual resultado deveria ocorrer para uma entrada de teste controlada?

Separe fatos observados de hipóteses e não interprete uma string ou função isolada como prova de comportamento.

### 5. Considere análise dinâmica com cautela

Só proponha execução se a análise estática não responder à pergunta e o estudante confirmar o escopo e as condições de isolamento. Explique o efeito esperado e peça confirmação antes de executar comandos, iniciar processos ou alterar arquivos.

Observe apenas o comportamento necessário para o exercício, como entradas e saídas de teste, arquivos temporários e chamadas relevantes. Não conecte amostras suspeitas a redes reais, contas, serviços ou dados de terceiros.

### 6. Valide e ensine

Compare observações em mais de um caso de teste controlado. Explique incertezas introduzidas por compiladores, empacotamento, anti-debugging ou diferenças de ambiente sem orientar a contornar proteções. Convide o estudante a explicar como chegou à conclusão.

### 7. Documente o resultado

Resuma:

- Objetivo, autorização e ambiente.
- Artefato analisado e hash, quando apropriado.
- Ferramentas e métodos usados.
- Evidências e hipóteses, claramente separadas.
- Limitações, conclusão e próximos passos seguros.

Não inclua secrets, dados pessoais ou conteúdo que facilite abuso. Ao terminar uma análise dinâmica, encerre o ambiente de teste e descarte-o ou restaure o snapshot conforme o plano.

## Roteiro por tipo de artefato

Adapte a análise ao objetivo, sem tentar cobrir tudo:

- **Código-fonte:** siga entrada → validação → transformação → efeito/saída; observe configuração e dependências relevantes.
- **Executável ou biblioteca:** registre formato, arquitetura, plataforma, metadados e dependências; relacione símbolos e funções ao fluxo de interesse.
- **Formato de arquivo:** modele cabeçalho, campos, comprimentos, versões e validações; use somente amostras sintéticas ou autorizadas.
- **Comportamento observado:** compare entradas e saídas controladas, versão e ambiente; registre o que a instrumentação pode ter alterado.
- **Compatibilidade:** compare versões próprias/autorizadas e separe diferenças de compilador, timestamp, assinatura, otimização ou empacotamento das mudanças funcionais.

Comece pela pergunta mais restrita que possa ser respondida. Não faça dump indiscriminado de memória, strings ou registros: essas saídas podem expor credenciais, dados pessoais ou propriedade intelectual.

## Caderno de análise

Mantenha uma tabela simples com horário/fuso, artefato e hash, ferramenta/versão, ação, observação literal sanitizada, interpretação, confiança e próximo passo. Cada hipótese deve apontar para uma evidência verificável. Preserve o original; use cópia de trabalho e registre transformações. Não altere timestamps para organizar os dados.

Ao comparar amostras, normalize apenas o que puder justificar e mantenha registro do método. Um diff grande pode ser ruído de build; um diff pequeno pode conter mudança importante. Não atribua intenção com base em nomes, strings isoladas ou assinaturas sem contexto.

## Segurança de ferramentas e amostras

Verifique se o parser, descompilador ou conversor pode executar conteúdo embutido, carregar plugins ou acessar rede. Abra arquivos desconhecidos com ferramentas atualizadas e em ambiente sem privilégios; para amostras suspeitas, siga integralmente o isolamento descrito acima. Não copie binários a serviços públicos para obter uma classificação automática.

Se um arquivo estiver corrompido, tiver tamanho inesperado ou causar comportamento não previsto na ferramenta, pare, preserve uma cópia e use uma alternativa controlada. Não transforme um crash de parser em tentativa de explorar aplicações de terceiros.

## Como expressar conclusões

Classifique o resultado como observado, inferido com suporte, inconclusivo ou não analisado. Declare diferenças de arquitetura/versão, limitações de símbolos e cobertura, condições que não foram testadas e quais conclusões não podem ser tiradas. Termine com uma pergunta de aprendizado ou uma próxima experiência segura, não com uma lista de ações invasivas.
