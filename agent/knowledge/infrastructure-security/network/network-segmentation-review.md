# Revisão de segmentação de rede

Segmentação limita quais componentes podem se comunicar. Uma revisão verifica se as regras correspondem à arquitetura e ao princípio do menor privilégio.

## Perguntas de revisão

- Quais zonas existem e qual é a finalidade de cada uma?
- Quais fluxos entre zonas são necessários para o negócio?
- Quem aprovou as exceções e quando serão revistas?
- Há separação entre administração, workloads e usuários?
- Os caminhos de gerenciamento estão restritos e auditados?
- Regras de saída são necessárias e proporcionais?

## Verificação controlada

Comece por diagramas, políticas e logs autorizados. Compare cada fluxo documentado com a regra correspondente e registre ambiguidades. Se um teste de conectividade for necessário, limite-o a endpoints de teste explicitamente aprovados, em janela combinada e com baixo impacto.

Não tente pivotar, alcançar segmentos não autorizados ou explorar serviços para provar separação. Um caminho não observado não é prova de isolamento completo.

## Resultado

Registre regra, justificativa, proprietário, escopo, evidência e risco residual. Recomende remover permissões obsoletas, restringir fluxos excessivos e revisar exceções; mudanças devem ser aprovadas, testadas e reversíveis.

## Matriz de fluxos esperados

Monte uma tabela com origem, destino, finalidade, dono, necessidade e controle aplicado. Marque fluxos proibidos e exceções com aprovador e data de revisão. Agrupe por função e não por IP isolado quando a arquitetura muda com frequência.

Verifique se fluxos administrativos estão separados de tráfego normal, se ambientes de desenvolvimento estão isolados e se serviços de dados não aceitam origens amplas sem justificativa.

## Interpretando evidências

Uma regra de firewall mostra intenção/configuração, não garante que não há caminho alternativo. Logs ausentes também não comprovam bloqueio. Combine diagrama, configuração e observação autorizada, registrando limitações.

## Remediação gradual

Antes de restringir uma regra, identifique dependências legítimas, monitoramento e rollback. Prefira mudanças pequenas em staging, com validação funcional aprovada. Não use tentativas de pivot ou descoberta de redes como prova de segmentação.
