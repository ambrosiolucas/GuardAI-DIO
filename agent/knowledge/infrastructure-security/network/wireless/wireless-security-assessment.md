# Avaliação de segurança wireless

Este guia orienta a revisão defensiva de redes Wi-Fi próprias ou explicitamente autorizadas. A presença de um sinal, SSID ou dispositivo no alcance de rádio não indica autorização para interagir com ele.

## Objetivos

- Confirmar que autenticação e criptografia correspondem à política aprovada.
- Verificar se redes corporativas, convidadas, IoT e administração têm limites claros.
- Avaliar gestão de access points/controladoras, manutenção e proteção de credenciais.
- Verificar se eventos relevantes são registrados, monitorados e encaminhados.
- Recomendar mudanças proporcionais sem interromper usuários ou coletar tráfego desnecessário.

## Modelo mínimo

Registre APs/controladoras, SSIDs, propósito de cada rede, método de autenticação, VLAN/zona de destino, proprietário, local, dependências e população de dispositivos. Diferencie plano de gestão dos APs, autenticação dos clientes e tráfego encaminhado pela WLAN.

Uma rede sem fio inclui infraestrutura de rádio, controladoras, sistemas de identidade, serviços de endereço/nome, gateways, dispositivos e processos operacionais. Uma configuração segura de AP não compensa uma política de identidade fraca ou segmentação inadequada no restante da rede.

## Método

1. Confirme autorização, local físico, inventário e limites no guia de escopo wireless.
2. Revise diagramas, baseline, exportações sanitizadas e logs autorizados antes de qualquer observação ativa.
3. Avalie autenticação, criptografia, administração, segmentação e monitoramento conforme os guias específicos.
4. Compare política aprovada, configuração observada e evidência operacional; registre divergências.
5. Priorize por exposição, sensibilidade, privilégios, número de usuários/dispositivos e impacto de alteração.
6. Recomende correção com owner, janela, validação e rollback.

## Evidência e privacidade

Anote origem, data, versão do firmware/controladora, configuração relevante e confiança. Não registre chaves, PSKs, certificados privados, identidades de clientes ou captura integral de tráfego. Se a coleta passiva for indispensável, defina aprovação, filtro, período, retenção e descarte antes de começar.

Classifique conclusões:

- **Declarada:** política ou diagrama fornecido pelo proprietário.
- **Configurada:** parâmetro observado em configuração autorizada.
- **Observada:** evento em log ou inventário operacional aprovado.
- **Validada:** resultado de teste expressamente autorizado no ambiente delimitado.

Uma política/documento não prova a configuração implantada; ausência de logs também não prova ausência de atividade.

## Limites

Não tente quebrar credenciais, capturar/usar handshakes, desautenticar clientes, personificar redes, interferir no espectro ou acessar APs alheios. Não assuma que um SSID de aparência genérica é um laboratório. Se não for possível identificar o proprietário ou o limite de rádio, mantenha a atividade em revisão documental.
