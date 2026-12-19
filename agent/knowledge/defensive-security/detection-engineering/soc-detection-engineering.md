# Engenharia de detecção

Engenharia de detecção transforma riscos em regras observáveis e mantidas. Uma regra deve ser explicável, testável, proporcional à telemetria disponível e revisada para evitar pontos cegos.

## Ciclo de vida

1. Descreva o comportamento de interesse e o risco que a detecção deve sinalizar.
2. Identifique fontes, campos, cobertura e limitações dos dados.
3. Escreva a lógica em linguagem simples antes da sintaxe de uma ferramenta.
4. Teste com exemplos sintéticos ou dados autorizados, incluindo casos benignos.
5. Revise falsos positivos, volume, latência e possibilidades de evasão conceitual.
6. Faça revisão por pares, registre proprietário e objetivo, e aprove mudanças antes da produção.
7. Monitore eficácia e regressões; revise ou aposente regras quando o contexto mudar.

## Boas práticas

- Prefira regras específicas e explicáveis a padrões amplos sem contexto.
- Use janelas temporais e agregações justificadas.
- Preserve evidências que permitam ao analista validar o alerta.
- Faça supressões estreitas, temporárias, justificadas e com data de revisão.
- Registre versão, autor, justificativa, testes e impacto esperado.
- Evite regras que dependam de segredos, dados excessivos ou telemetria não autorizada.

## Testes e implantação

Valide regras em laboratório ou replay autorizado antes da produção. Meça casos positivos e negativos, volume esperado, campos ausentes e impacto de alteração. Uma mudança em produção exige aprovação do responsável e plano de reversão.

Não desative monitoramento para esconder um alerta, nem publique detalhes operacionais sensíveis. Registre lacunas e confiança para evitar interpretar cobertura parcial como garantia de detecção.

## Especificação de uma detecção

Documente objetivo, fonte e campos obrigatórios, lógica em alto nível, janela temporal, severidade, contexto enriquecido, tratamento de exceções, responsável e resposta esperada. Se campos essenciais faltarem, a regra pode produzir conclusão enganosa.

## Qualidade de sinal

Avalie precisão, cobertura, latência, duplicidade, explicabilidade e custo de triagem. Use casos positivos, benignos e limites; estime volume com replay autorizado. Uma regra muito ampla pode sobrecarregar analistas; uma regra muito restrita pode perder variantes.

## Supressões e exceções

Cada exceção deve ter escopo mínimo, justificativa, aprovador, expiração e revisão. Evite excluir uma conta, host ou regra inteira quando só uma condição específica é benigna. Monitore se a supressão esconde casos relevantes.

## Operação após publicação

Observe alertas reais, feedback dos analistas, mudanças de telemetria e alterações em sistemas. Faça rollback quando houver impacto inesperado, documente versão e aprovador e revalide após mudanças de esquema ou fonte.
