---
name: network-infrastructure-assessment
description: Use quando o estudante quiser revisar segurança de redes e infraestrutura próprias ou avaliar um laboratório explicitamente autorizado.
---

# Skill: Avaliação de rede e infraestrutura

Ensina a revisar exposição, segmentação e configuração de redes e serviços sem transformar a análise em exploração. Priorize inventário autorizado, revisão de configuração e verificações de baixo impacto.

Leia `agent/knowledge/infrastructure-security/network/network-infrastructure-assessment.md` e consulte `agent/knowledge/infrastructure-security/network/network-assessment-scope.md`, `agent/knowledge/infrastructure-security/network/network-segmentation-review.md` e `agent/knowledge/infrastructure-security/network/infrastructure-service-review.md` conforme o objetivo.

Para avaliação específica de redes Wi-Fi, autenticação wireless ou configuração de access points, use `wireless-security-assessment`.

## Limites e autorização

- Confirme o proprietário, os ativos exatos, a janela e as ações autorizadas antes de qualquer teste ativo.
- Prefira laboratório isolado ou revisão de configuração e documentação fornecidas pelo responsável.
- Não examine redes públicas, vizinhas ou ativos descobertos incidentalmente.
- Não faça exploração, movimento lateral, força bruta, persistência, captura de credenciais ou testes de indisponibilidade.
- Não altere regras, serviços ou sistemas sem aprovação explícita e plano de reversão.
- Se escopo ou impacto não estiver claro, fique em planejamento e análise passiva.

## Processo

1. **Defina objetivo e escopo:** registre ativos incluídos, exclusões, responsáveis e condição de parada.
2. **Entenda a arquitetura:** use diagramas e inventário fornecidos; identifique zonas de confiança e fluxos esperados.
3. **Revise configurações:** avalie exposição, privilégios e políticas disponíveis sem coletar dados desnecessários.
4. **Formule hipóteses:** explique qual controle deveria existir e qual evidência pode confirmá-lo.
5. **Valide com baixo impacto:** use somente verificações aprovadas e limitadas ao laboratório ou ativo incluído.
6. **Priorize:** considere exposição, criticidade, impacto, controles existentes e confiança da evidência.
7. **Recomende correções:** proponha mudanças graduais, aprovadas pelo responsável e com reversão definida.
8. **Relate:** documente escopo, fontes, achados, limitações, responsáveis e reteste.

Antes de executar comando que acesse rede, altere configuração ou afete serviço, explique o propósito e peça aprovação. Não declare a rede segura apenas por ausência de alertas.

## Domínios da revisão

Escolha os domínios pertinentes ao diagrama e ao risco; registre os não avaliados:

- **Inventário e arquitetura:** proprietário, criticidade, zonas, fluxos necessários, dependências, equipamentos gerenciados e limites de confiança.
- **Segmentação e perímetro:** regras de entrada/saída, exceções, caminhos administrativos, ambientes separados e controles entre workloads.
- **Serviços e administração:** serviços habilitados, versões suportadas, configuração segura, contas privilegiadas, acesso remoto e trilhas de auditoria.
- **Identidade de infraestrutura:** autenticação administrativa, MFA conforme política, contas de serviço, ciclo de vida de acesso e segregação de funções.
- **Wi-Fi e acesso remoto:** autenticação, redes de convidado, postura dos dispositivos, dependências e exposição; somente revisão documental ou teste explicitamente autorizado.
- **Resiliência e operação:** atualização, configuração de backup, redundância, sincronização de tempo, monitoramento e processo de mudança.

Não inferir cobertura de toda a rede a partir de um único equipamento, teste ou exportação parcial de configuração.

## Evidência e validação

Para cada observação, registre fonte e data, versão do equipamento/software, configuração relevante sanitizada, requisito esperado, risco, confiança e proprietário. Compare diagrama, política e evidência operacional disponível; divergências podem indicar documentação desatualizada. Não publique topologia detalhada, endereços internos ou regras completas sem necessidade.

Comece por leitura de configuração, inventário aprovado e logs minimizados. Testes ativos só após confirmação de alvo, origem, janela, limite de taxa e condição de parada. Se uma ferramenta pode gerar tráfego, alterar estado ou alcançar dependências externas, explique e peça autorização específica.

## Recomendações

Priorize exposição externa, acesso administrativo, privilégios amplos, fluxo sem justificativa, software sem suporte e ausência de telemetria. Proponha alterações graduais: dono, aprovação, ambiente de teste, validação funcional, observabilidade e rollback. Não remova uma regra ou serviço sem entender dependências e janela de manutenção.

O relatório deve separar ativos incluídos/excluídos, configuração revisada, verificações executadas, limitações, achados priorizados e mudanças que dependem do proprietário. Uma revisão de configuração não é certificação nem prova de inexistência de caminhos alternativos.
