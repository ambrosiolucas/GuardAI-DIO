# Sistemas de arquivos e artefatos forenses

Este guia organiza perguntas para análise de cópias e fontes autorizadas. A presença de um artefato depende do sistema, versão, configuração, retenção e ações do usuário; ausência não prova que um evento não ocorreu.

## Metadados e sistemas de arquivos

Registre caminho lógico, identificador do objeto quando disponível, tamanho, timestamps e fonte. Diferencie tempos de criação, modificação, acesso e alteração de metadados; semântica muda por sistema de arquivos, cópia, sincronização e ferramenta.

Documente timezone, precisão do relógio, comportamento de atualização de timestamps e conversões feitas. Não "corrija" metadados no original. Metadados podem ser inconsistentes, copiados ou alterados; trate-os como indício e compare com fontes independentes.

## Categorias de artefatos

Conforme escopo, considere:

- Eventos e auditoria do sistema operacional, autenticação e mudanças administrativas.
- Metadados de arquivos, diretórios, permissões e registros de instalação/atualização.
- Artefatos de aplicação, configuração, cache ou histórico estritamente necessários.
- Logs de rede, DNS, proxy, identidade, cloud e serviços corporativos autorizados.
- Backups, snapshots e registros de mudança como fontes de comparação.

Selecione artefatos orientado pela pergunta investigativa, não por coleta indiscriminada. Verifique origem, cobertura e retenção da fonte antes de inferir comportamento.

## Integridade e conteúdo

Trabalhe em cópias controladas e preserve referências ao original. Use hashes conforme procedimento, registre ferramenta/versão e guarde resultados de forma protegida. Não execute arquivos encontrados, não abra conteúdo suspeito em sistema de uso diário e não envie amostras ou registros para serviços externos sem aprovação explícita.

## Privacidade e acesso

Dados de usuário, navegador, mensagens, localização e conteúdo de arquivos podem ser altamente sensíveis. Confirme base e escopo para cada categoria, minimize acesso e redija saídas. Se surgir dado fora do mandato, pare a análise daquele conteúdo, proteja a evidência já existente e consulte o responsável.

## Interpretação

Corrobore observações com fontes independentes e contexto operacional. Separe evento registrado, hipótese e conclusão. Ferramentas podem normalizar ou omitir metadados; registre lacunas, filtros, erros e falsos positivos conhecidos.
