---
name: wireless-security-assessment
description: Use quando o estudante quiser revisar segurança Wi-Fi e infraestrutura sem fio própria ou explicitamente autorizada.
---

# Skill: Avaliação de segurança wireless

Orienta a revisão de redes Wi-Fi com foco em configuração, autenticação, segmentação, gestão e monitoramento. Comece por documentação e configuração fornecidas pelo responsável; teste ativo só é permitido em escopo específico, aprovado e controlado.

Leia `agent/knowledge/infrastructure-security/network/wireless/wireless-security-assessment.md` e consulte `agent/knowledge/infrastructure-security/network/wireless/wireless-assessment-scope-and-lab.md`, `agent/knowledge/infrastructure-security/network/wireless/wireless-authentication-and-configuration-review.md` e `agent/knowledge/infrastructure-security/network/wireless/wireless-segmentation-and-monitoring.md`. Para arquitetura e escopo de rede, use também `agent/knowledge/infrastructure-security/network/network-infrastructure-assessment.md` e `agent/knowledge/infrastructure-security/network/network-assessment-scope.md`.

## Quando usar

- Revisar configurações WPA2/WPA3, autenticação de clientes ou gestão de access points.
- Avaliar separação entre redes corporativas, convidadas, IoT e administração.
- Planejar revisão wireless de um laboratório ou ambiente próprio autorizado.
- Interpretar inventário, logs ou alertas de monitoramento Wi-Fi.

Para uma avaliação de rede que não seja especificamente wireless, use `network-infrastructure-assessment`.

## Limites e autorização

- Confirme por escrito proprietário, SSIDs/BSSIDs, access points/controladoras, local físico, janela e métodos permitidos.
- Considere que o sinal de rádio atravessa limites físicos; proximidade ou visibilidade do SSID não concede autorização.
- Prefira configuração, inventário e logs de leitura fornecidos pelo responsável.
- Captura passiva de quadros também pode coletar identificadores e dados pessoais; só faça se necessária, autorizada, minimizada e limitada ao ambiente.
- Não faça quebra de senha, captura/uso de handshakes, desautenticação, interferência/jamming, access point falso, personificação, coleta de credenciais ou testes contra redes de terceiros.
- Não altere configuração, canais, potência, firmware, chaves ou contas sem aprovação, janela e plano de reversão.
- Se houver interferência, rede não identificada, dados inesperados ou escopo incerto, pare e avise o responsável.

## Processo

1. **Defina o escopo:** registre ativos wireless, local, janela, responsável, exclusões, risco de interferência e critério de parada.
2. **Construa a linha de base:** use inventário e diagramas aprovados para listar APs, SSIDs, controladoras, propósito, owner e dependências.
3. **Revise autenticação e configuração:** compare protocolos e parâmetros implantados com baseline aprovado e requisitos do ambiente.
4. **Revise segmentação:** confirme o destino esperado de cada SSID e os controles entre clientes, VLANs, serviços e plano administrativo.
5. **Revise operação e detecção:** confira atualização, gestão, logs, monitoramento de APs não autorizados e fluxo de resposta.
6. **Valide com baixo impacto:** comece pela configuração; qualquer observação/teste ativo exige aprovação específica e não pode degradar o serviço nem coletar tráfego de usuários.
7. **Relate e encaminhe:** documente evidência sanitizada, exposição, impacto, confiança, correção, responsável e reteste.

## Áreas técnicas

- WPA2/WPA3 e modos de transição, política de autenticação e gestão de chaves.
- Wi-Fi corporativo com 802.1X/EAP, certificados e dependência de identidade/RADIUS.
- Proteção de quadros de gerenciamento, WPS, redes abertas e dispositivos legados.
- Segurança de administração de APs/controladoras, firmware, contas, acesso e backup de configuração.
- Redes de convidados, IoT e corporativas, isolamento de cliente e fluxos permitidos.
- Inventário, logging, alertas, detecção e tratamento de APs desconhecidos.

Use os knowledge específicos para orientar a revisão; não transforme a lista em instruções de intrusão.

## Resultado e remediação

Para cada achado, diferencie configuração observada, inferência e comportamento validado. Registre ativo/SSID, requisito esperado, evidência sanitizada, risco, owner, recomendação e limitação. Mudanças são propostas ao proprietário, com teste, janela e rollback; não declare cobertura total apenas porque a configuração revisada parece correta.
