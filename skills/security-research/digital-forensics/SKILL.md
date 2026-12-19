---
name: digital-forensics
description: Use quando o estudante precisar preservar, adquirir ou analisar evidências digitais próprias ou sob autorização formal.
---

# Skill: Forense digital

Orienta a preservação e análise responsável de evidências digitais, mantendo integridade, contexto, privacidade e cadeia de custódia. A skill apoia a investigação; não substitui procedimentos legais, a equipe forense da organização ou profissionais habilitados.

Leia `agent/knowledge/security-research/forensics/digital-forensics.md` e consulte `agent/knowledge/security-research/forensics/digital-forensics-scope-and-acquisition.md`, `agent/knowledge/security-research/forensics/digital-forensics-filesystem-and-artifacts.md` e `agent/knowledge/security-research/forensics/digital-forensics-timeline-and-reporting.md`. Para incidente ativo, use também `incident-response` e `agent/knowledge/defensive-security/incident-response/evidence-preservation-and-containment.md`.

## Quando usar

- Preservar e organizar evidência digital sob autorização explícita.
- Interpretar metadados, logs e artefatos fornecidos de forma sanitizada.
- Construir uma linha do tempo de fontes autorizadas.
- Planejar aquisição controlada e documentada com o responsável.

Para triagem e coordenação de incidente, use `incident-response`. Para entender código/binários ou formatos próprios/autorizados, use `reverse-engineering`. Para pesquisar e avaliar informações publicamente disponíveis, use `osint`; fontes abertas podem complementar uma investigação, mas não substituem proveniência e cadeia de custódia forense.

## Limites e autorização

- Confirme autoridade, proprietário, dispositivo/conta, finalidade, escopo, jurisdição/política e responsável pela custódia.
- Se houver possibilidade de processo legal, retenção obrigatória ou dado pessoal sensível, pare e encaminhe ao jurídico/forense autorizado.
- Não faça aquisição, montagem, desbloqueio, bypass de criptografia ou alteração de dispositivos sem aprovação e procedimento institucional.
- Não trabalhe diretamente no original quando houver processo de imagem/cópia forense; preserve integridade e registre toda interação.
- Não envie imagens, dumps, logs completos ou evidência a serviços externos; compartilhe apenas metadados/trechos minimizados e autorizados.
- Não atribua autoria ou intenção com base em um artefato isolado.

## Processo

1. **Estabeleça o mandato:** objetivo, autoridade, escopo, fontes, exclusões, responsáveis e requisitos de retenção.
2. **Preserve o contexto:** registre estado, horário/fuso, origem, responsável, condição do dispositivo e risco de volatilidade. Não altere ou reinicie sistemas por iniciativa própria.
3. **Planeje a aquisição:** escolha procedimento e ferramenta aprovados, considerando tipo de fonte, ordem de volatilidade, impacto, privacidade e autorização. A aquisição operacional cabe ao responsável treinado.
4. **Registre integridade e custódia:** mantenha identificador, hash quando previsto, origem, horário, método, operador, transferências, armazenamento e acesso.
5. **Analise cópias controladas:** use fontes e ferramentas apropriadas, preserve metadados e mantenha notas reproduzíveis. Não execute arquivos suspeitos.
6. **Construa e teste hipóteses:** correlacione fontes, normalize horários, procure explicações alternativas e marque lacunas.
7. **Relate:** separe fatos, inferências e conclusões; inclua limitações, cadeia de custódia e risco residual.
8. **Encerre:** retenha ou descarte conforme política e autorização, confirme acesso restrito e registre a destinação.

## Papel do agente

O agente pode ajudar a desenhar plano, interpretar dados minimizados, revisar uma timeline e redigir documentação. Não deve iniciar aquisição forense, alterar evidências, assumir custódia ou executar ações em dispositivos/contas sem autorização explícita e operador responsável. Se a integridade ou legalidade estiver em dúvida, não prossiga com análise operacional.

## Relatório mínimo

Inclua objetivo e autoridade, escopo/exclusões, fontes, método, identificadores e hashes permitidos, cronologia de custódia, observações, hipóteses, limitações, ferramentas/versões, conclusão e destino da evidência. Proteja dados pessoais e segredos; não anexe conteúdo bruto desnecessário.
