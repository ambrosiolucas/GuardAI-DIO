# Análise de formatos de arquivo

Este guia ensina a entender formatos próprios, abertos ou autorizados por comparação controlada de arquivos. A meta é documentar a estrutura e melhorar interoperabilidade, não explorar leitores ou contornar proteção.

## Preparação

- Confirme origem, direitos de análise e objetivo.
- Use cópias e preserve os originais com hashes.
- Prefira arquivos pequenos criados por você, com conteúdo fictício.
- Não use documentos privados ou dados de terceiros sem autorização.
- Não abra amostras desconhecidas em um parser ou visualizador vulnerável fora de um ambiente apropriado.

## Método diferencial

1. Gere um arquivo mínimo usando um produtor conhecido.
2. Registre os valores e opções usados.
3. Mude um único atributo por vez e gere outra amostra.
4. Compare tamanho, cabeçalho, campos, offsets e regiões alteradas.
5. Formule uma hipótese sobre a estrutura.
6. Teste a hipótese em mais de um arquivo de exemplo.
7. Marque cada campo como confirmado, provável ou desconhecido.

Observe magic bytes, versão, ordem dos bytes, comprimentos, delimitadores, checksums e blocos repetidos quando aplicável. Não trate uma correlação entre bytes e atributo como prova até repetir o teste.

## Testes de parser

Ao avaliar um parser próprio, prefira testes unitários e entradas sintéticas com limites pequenos. Faça validação de comprimento, versão e valores antes de processar o conteúdo. Qualquer fuzzing deve ser limitado a código próprio ou autorizado, em processo local descartável, com limites de tempo e memória e sem rede ou dados reais.

Não use arquivos especialmente construídos para atacar leitores de terceiros ou serviços públicos. Se ocorrer travamento ou corrupção de dados, preserve apenas as evidências mínimas, interrompa o teste e corrija o parser em laboratório.

## Documentação

Para cada estrutura conhecida, descreva nome do campo, posição ou regra, tipo, faixa válida, origem da evidência e confiança. Inclua exemplos fictícios mínimos e limitações de compatibilidade. Não documente segredos ou detalhes de um formato proprietário que não possa ser compartilhado.

## Modelo de estrutura

Desenhe a sequência de blocos e registre offset, tamanho, tipo, endianness, versão, regra de validação e evidência que sustenta cada campo. Identifique comprimentos declarados, campos opcionais, alinhamento e checksums sem assumir que um campo desconhecido é seguro ou irrelevante.

## Testes de compatibilidade

Mantenha uma matriz de produtor × versão × caso sintético. Confirme se pequenas mudanças no input correspondem às diferenças esperadas no arquivo. Teste arquivos mínimos, campos ausentes, versões suportadas e valores limite em parser próprio e isolado.

## Validação do parser

Um parser deve validar comprimentos e limites antes de alocar ou processar dados, rejeitar estruturas inconsistentes com erro controlado e evitar interpretar conteúdo como código. Testes automatizados ou fuzzing limitado só devem ocorrer em parser próprio/autorizado, sem rede, com limites de tempo/memória e sem dados reais.

Não transforme uma descoberta de robustez em instrução de exploração de leitores de terceiros. Documente crash de modo sanitizado e corrija a validação na implementação sob controle do estudante.
