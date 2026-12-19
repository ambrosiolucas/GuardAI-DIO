# Fundamentos de engenharia reversa

Este guia apoia a skill `reverse-engineering`. Engenharia reversa é o processo de inferir estrutura ou comportamento de um programa, binário ou formato a partir de artefatos e observações. Use-a para aprendizado, depuração, interoperabilidade e análise defensiva em materiais próprios ou autorizados.

## Conceitos básicos

- **Código-fonte:** representação escrita por pessoas antes da compilação ou interpretação.
- **Binário:** arquivo executável ou biblioteca em formato específico de uma plataforma.
- **Disassembler:** representa instruções de máquina como assembly.
- **Decompiler:** tenta reconstruir uma representação de alto nível; o resultado é aproximado, não o código-fonte original.
- **Análise estática:** examina o artefato sem executá-lo.
- **Análise dinâmica:** observa o programa em execução; pode alterar o sistema e exige controles adicionais.
- **Símbolos e metadados:** nomes e informações que ajudam a entender estrutura, mas podem estar ausentes ou incompletos.

Compiladores, otimizações, empacotamento e diferenças de arquitetura limitam o que se pode concluir. Uma string ou função isolada não prova o comportamento do programa.

## Fluxo de trabalho

1. **Defina objetivo e autorização:** identifique o proprietário, a origem do artefato, o propósito e restrições de licença.
2. **Preserve o original:** trabalhe em uma cópia, registre versão e hash e evite modificar a evidência original.
3. **Identifique o formato:** determine tipo de arquivo, plataforma, arquitetura e metadados sem executar conteúdo.
4. **Comece pelo método menos arriscado:** leia código e documentação disponíveis; depois examine cabeçalhos, símbolos, strings e dependências.
5. **Forme hipóteses:** relacione entradas, transformações e saídas possíveis; anote o grau de confiança.
6. **Use análise dinâmica só se necessária:** peça confirmação e use um ambiente descartável e isolado quando o artefato for desconhecido ou suspeito.
7. **Valide:** compare observações com casos controlados e registre limitações.
8. **Documente:** separe evidências de inferências e mantenha dados sensíveis fora das notas.

## Análise de formatos de arquivo

Para entender um formato próprio ou aberto:

- Preserve exemplos originais e registre a origem.
- Compare arquivos pequenos criados com entradas conhecidas e fictícias.
- Identifique cabeçalho, versão, campos, comprimentos, ordem dos bytes e possíveis checksums.
- Faça mudanças de um atributo por vez e compare as diferenças.
- Documente o que foi confirmado e o que ainda é hipótese.
- Não use arquivos de terceiros com dados pessoais ou confidenciais sem autorização.

## Ferramentas

Ferramentas como Ghidra e Cutter podem ajudar a navegar em binários autorizados. Utilitários de identificação, hashing e inspeção de metadados são bons pontos de partida. Use somente ferramentas obtidas de fontes confiáveis, em arquivos locais, e não envie amostras confidenciais a serviços externos.

Ao mostrar resultados ao estudante, o agente deve ocultar credenciais, tokens, dados pessoais e informações internas que apareçam em strings ou logs.

## Amostras suspeitas

- Prefira triagem estática e análise por uma equipe responsável.
- Não execute amostras em máquinas de uso diário ou com dados reais.
- Se a execução for indispensável e autorizada, use uma VM descartável sem rede, pastas compartilhadas ou credenciais, com snapshot restaurável.
- Não instrua a remover proteções, melhorar malware, criar evasão ou transformar a amostra em ferramenta operacional.
- Se o ambiente não for adequado, não execute; explique como preservar o arquivo e encaminhá-lo com segurança.

## Restrições e comunicação

Não contorne DRM, licenças, controles de acesso ou anti-cheat; não extraia secrets de software alheio nem use a análise para explorar sistemas. Considere leis, termos de licença e regras da organização.

No resultado, registre objetivo, autorização, artefato e hash quando apropriado, ferramentas, observações, hipóteses, limitações e próximos passos seguros.

## Mapeamento de comportamento

Comece por uma pergunta pequena, como entender uma entrada ou explicar um crash em programa próprio. Mapeie função de entrada, transformação e saída, anotando chamadas e dados relevantes. Um grafo de chamadas ajuda a navegar, mas código indireto, callbacks, plugins e otimizações podem esconder caminhos.

Separe:

- **Observação:** símbolo, instrução, referência ou comportamento visto na ferramenta.
- **Interpretação:** função provável daquele elemento.
- **Confiança:** evidências independentes que sustentam a leitura.

## Comparação de versões

Ao comparar builds próprios/autorizados, registre compilador, arquitetura, opções, dependências e hashes. Diferenças binárias podem vir de timestamp, assinatura, otimização ou empacotamento; procure mudanças estruturais antes de inferir comportamento. Preserve amostras originais e não publique código de terceiros.

## Limites de conclusão

Descompiladores produzem aproximações; símbolos podem estar ausentes; comportamento pode depender de entrada ou ambiente. Não declare função maliciosa só por nome/strings nem segurança por não encontrar strings suspeitas. Explique como reproduzir a observação em artefato permitido e quais partes ficaram sem análise.
