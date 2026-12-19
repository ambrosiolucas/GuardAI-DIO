# Segmentação e monitoramento de redes wireless

Uma WLAN herda os riscos da rede para a qual encaminha tráfego. Esta revisão relaciona SSIDs, identidades, segmentos e controles operacionais sem tentar alcançar zonas não autorizadas.

## Matriz SSID e destino

Para cada SSID, documente propósito, owner, grupo de usuários/dispositivos, autenticação, VLAN/zona de destino, serviços necessários, egress, isolamento de clientes e prazo de revisão. Compare a matriz com a configuração aprovada e com regras de rede disponíveis.

Avalie separação entre:

- Clientes corporativos e visitantes.
- Dispositivos IoT/operacionais e estações de trabalho.
- Plano administrativo de AP/controladora e tráfego de usuários.
- Ambientes de teste e redes de produção.

Verifique se fluxos entre segmentos são justificados, limitados e auditados. Considere dependências legítimas, como DNS, DHCP, impressão e descoberta de serviços, sem abrir acesso amplo por conveniência.

## Isolamento e identidade

Revise isolamento entre clientes conforme o uso, controles de acesso após autenticação e se identidade/dispositivo influencia a autorização da rede. Uma associação bem-sucedida ao SSID não deve ser interpretada como autorização irrestrita para todos os recursos internos.

## Inventário e detecção

Compare APs/controladoras observados em inventários e fontes autorizadas. Eventos sobre APs desconhecidos precisam de triagem por owner; "desconhecido" não comprova que o AP seja malicioso. Revise disponibilidade de logs de autenticação, mudanças de configuração, alertas de falha e processo de escalonamento.

Não faça varredura de rádio ou captura de quadros fora de escopo. Para observação passiva autorizada, minimize campos, duração, armazenamento e acesso; evite payload de tráfego e dados de clientes.

## Interpretação

Uma regra documentada prova intenção, não isolamento efetivo. Uma captura ou log parcial também não prova cobertura completa. Registre fonte, período, lacunas, timezone, mudanças recentes e confiança da conclusão.

## Remediação

Recomende ajustes mínimos de VLAN/ACL, isolamento, identidade e monitoramento com owner, análise de dependências, teste de compatibilidade, janela e rollback. Não altere segmentação ou potência/canal dos APs durante a avaliação sem autorização explícita.
