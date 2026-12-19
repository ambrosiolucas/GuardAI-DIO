# Análise estática de binários

Análise estática examina um artefato sem executá-lo. Use-a primeiro para software próprio ou autorizado e para triagem de arquivos suspeitos.

## Preservação e identificação

- Registre origem, nome, tamanho, data recebida e hash criptográfico.
- Trabalhe em uma cópia e mantenha o original inalterado.
- Identifique formato, arquitetura e plataforma com utilitários confiáveis.
- Não abra o arquivo com aplicações que possam executá-lo automaticamente.
- Não envie amostras privadas a serviços externos sem autorização.

## Inspeção gradual

1. Examine cabeçalhos, seções e metadados.
2. Observe símbolos, imports, dependências e informações de build disponíveis.
3. Use strings como pistas, não como prova; filtre ou oculte possíveis tokens, credenciais e dados pessoais.
4. Se necessário, use disassembler ou decompiler em modo local para explorar funções relevantes.
5. Relacione possíveis entradas, transformações e saídas antes de propor conclusões.

Ghidra e Cutter podem ajudar em binários autorizados. A descompilação é aproximada: nomes ausentes, otimizações, compiladores e empacotamento podem alterar a forma exibida. Não infira comportamento apenas por nomes de funções ou strings.

## Análise defensiva

Para amostras suspeitas, priorize identificação e observação estática. Registre indicadores com contexto e confiança, evitando compartilhar conteúdo executável ou segredos. Não tente remover proteções, melhorar malware, criar evasão ou produzir uma amostra funcional.

## Resultado

Separe evidências observáveis de hipóteses. Registre ferramentas e versões, hash, formato identificado, limitações e perguntas ainda sem resposta. Se a análise estática não for suficiente, não passe automaticamente à execução: avalie a necessidade e as condições de isolamento primeiro.

## Estrutura e fluxo

Construa uma visão progressiva:

1. Identificação do formato, arquitetura e entry point disponível.
2. Seções, imports/exports, símbolos e dependências.
3. Funções que processam entradas ou alteram dados relevantes.
4. Fluxo de controle e fluxo de dados até uma saída observável.
5. Hipóteses testáveis e grau de confiança.

Desassembly não revela sozinho propósito. Verifique contexto de chamada, tipos inferidos, convenções da plataforma e dependências.

## Saída segura de ferramentas

Strings podem conter tokens, caminhos internos ou dados pessoais. Filtre antes de compartilhar e nunca cole o dump inteiro. Não execute strings como comandos nem abra URLs encontradas sem autorização e análise de risco.

## False positives e limitações

Packers, símbolos removidos, otimizações, ofuscação e código gerado podem confundir ferramentas. Identifique incertezas, valide achados com mais de uma evidência estática e só recomende análise dinâmica quando necessária e isolada.
