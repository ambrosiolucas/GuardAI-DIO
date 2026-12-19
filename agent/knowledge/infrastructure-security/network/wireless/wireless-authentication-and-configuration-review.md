# Revisão de autenticação e configuração wireless

Este guia ajuda a revisar configurações de autenticação e gestão de WLAN a partir de políticas e fontes autorizadas. Use a baseline da organização, versão do equipamento e compatibilidade dos clientes; não aplique recomendações genéricas sem avaliar impacto.

## Criptografia e autenticação

- Identifique se a rede é corporativa, convidada, IoT ou de laboratório e qual padrão é permitido.
- Revise uso de WPA2/WPA3 e modos de transição segundo compatibilidade e política; identifique redes abertas ou mecanismos legados e seu propósito/isolamento.
- Para 802.1X/EAP, confira configuração aprovada do servidor de identidade, validação de certificados nos clientes, ciclo de vida de certificados e tratamento de falhas.
- Para redes com PSK, revise geração, distribuição, armazenamento, rotação e revogação por processo controlado; nunca peça nem registre o valor da chave.
- Verifique se a política de credenciais e identidade é consistente com a criticidade e a população de dispositivos.

## Proteções e parâmetros

Revise baseline de proteção de quadros de gerenciamento quando suportada, configuração de WPS, canais/potência conforme projeto de rádio, isolamento de clientes e opções que permitem acesso à administração. Não altere parâmetros em operação sem aprovação, validação de compatibilidade e rollback.

## Plano de administração

- Remova credenciais padrão por mudança aprovada e use identidades individuais quando possível.
- Restrinja a interface de gestão a caminhos administrativos autorizados, com autenticação forte, privilégio mínimo e logs.
- Revise firmware suportado, atualizações, backup de configuração e proteção de segredos exportados.
- Confirme que gestão em nuvem/controladora segue controles de identidade, acesso e auditoria da organização.

## Dispositivos e exceções

Mantenha inventário de clientes/dispositivos e necessidades de legado. Exceções devem ter owner, justificativa, escopo mínimo, controles compensatórios, expiração e revisão. Um dispositivo incompatível não deve levar à redução global da segurança sem avaliação documentada.

## Evidência e resultado

Registre parâmetro/política, fonte, versão, desvio, dependência e risco. Não inclua PSKs, material privado de certificado, identificadores de usuários ou capturas desnecessárias. Diferencie configuração declarada, valor observado e comportamento validado.
