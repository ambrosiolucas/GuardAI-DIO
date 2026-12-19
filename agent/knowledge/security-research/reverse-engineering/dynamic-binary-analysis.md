# Análise dinâmica de binários em laboratório

Análise dinâmica observa um programa enquanto executa. Como pode alterar o sistema, só deve ocorrer em artefatos próprios ou autorizados e em ambiente proporcional ao risco.

## Condições mínimas

Para um binário desconhecido ou suspeito, use uma VM descartável:

- Sem conexão de rede, credenciais, dados pessoais ou contas reais.
- Sem pastas compartilhadas, clipboard ou dispositivos do host.
- Com snapshot limpo, limites de recursos e procedimento de desligamento.
- Com ferramentas de monitoramento instaladas de fontes confiáveis.

Se essas condições não puderem ser atendidas, não execute a amostra. Prefira análise estática ou encaminhamento à equipe de resposta.

## Plano de observação

Antes de executar, defina uma hipótese e quais sinais mínimos podem respondê-la, por exemplo:

- Arquivos temporários criados ou alterados.
- Processos iniciados pelo programa.
- Bibliotecas carregadas.
- Eventos locais relevantes para a pergunta.
- Entradas e saídas de um caso de teste sintético.

Explique o efeito esperado, peça autorização e evite capturar conteúdo que possa conter segredos. Não habilite rede para observar comunicação suspeita nem interaja com infraestrutura externa.

## Execução controlada

Execute apenas a cópia de teste no snapshot isolado, por tempo limitado e com dados fictícios. Não desative proteções do sistema, não conceda privilégios desnecessários e não tente contornar anti-debugging ou outras proteções.

Se houver comportamento inesperado, instabilidade ou indício de que a amostra saiu do limite definido, interrompa e restaure o ambiente. Não copie a amostra para sistemas conectados.

## Interpretação e encerramento

Compare sinais observados com a hipótese inicial. Um evento isolado pode ser normal ou depender do ambiente; registre confiança, limitações e diferenças entre execução e análise estática.

Ao terminar, exporte somente evidência sanitizada, desligue a VM e reverta o snapshot. Não mantenha amostras suspeitas em pastas comuns ou serviços de compartilhamento.

## Baseline e coleta mínima

Registre o estado limpo da VM, versão do sistema, relógio, ferramentas e configuração de rede antes do teste. Defina somente os eventos necessários à hipótese; por exemplo, árvore de processos e alterações de arquivo relevantes. Evite captura indiscriminada de memória ou conteúdo pessoal.

Compare uma execução do programa de teste conhecido com a amostra, quando apropriado. Diferenças podem apontar comportamento relevante, mas dependem do ambiente e não confirmam intenção por si só.

## Contenção operacional

Use conta sem privilégios administrativos, limite tempo e recursos e não conecte mídias ou pastas do host. Não tente contornar mecanismos anti-debugging. Se a amostra tentar acessar rede ou recursos fora do laboratório, interrompa e restaure o snapshot.

## Registro

Para cada observação, anote horário/fuso, ação, processo relacionado, evidência sanitizada e confiança. Preserve o hash do original e trabalhe em cópia. Distinga comportamento observado, inferência e evento que a instrumentação pode ter alterado.
