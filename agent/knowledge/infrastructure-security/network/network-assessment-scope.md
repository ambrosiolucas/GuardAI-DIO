# Escopo para avaliação de rede

Este guia ajuda a definir limites antes de revisar ou testar uma rede.

## Defina por escrito

- Ativos específicos incluídos e seus proprietários.
- Ambiente e janela autorizada.
- Objetivos da avaliação e métodos permitidos.
- Exclusões explícitas: redes vizinhas, fornecedores, usuários e serviços compartilhados.
- Limites de taxa, disponibilidade e dados que não devem ser acessados.
- Contato responsável e condições para parar.
- Evidências permitidas, retenção e descarte.

Não deduza autorização por domínio, IP privado, conectividade ou propriedade aparente. A autorização deve cobrir o ativo e a ação planejada.

## Inventário seguro

Prefira inventários, diagramas, contratos de serviço e configurações fornecidos pelo responsável. Compare esses dados a fontes autorizadas de leitura. Não descubra hosts fora da lista aprovada nem siga referências para terceiros.

## Laboratório

Para treinamento, use uma rede própria e isolada, com máquinas descartáveis, endereçamento documentado, dados fictícios e restauração conhecida. Evite bridges para redes reais e desative conectividade externa desnecessária.

Se o escopo não puder ser delimitado, não faça teste ativo. Continue com revisão documental e perguntas para o proprietário.

## Fontes de inventário

Use CMDB, diagramas, contratos, IaC, inventário do provedor e informações do dono do serviço. Anote data e origem, porque inventários podem estar desatualizados. Reconcilie divergências com o responsável em vez de testar ativos desconhecidos para descobrir o que são.

Inclua dependências e limites compartilhados: endereços públicos compartilhados, CDN, DNS gerenciado, SaaS, ambientes multi-tenant e fornecedores precisam de delimitação explícita. O escopo deve descrever nomes e recursos autorizados, não apenas uma faixa ampla.

## Matriz de autorização

Para cada atividade, registre:

| Ativo | Método permitido | Janela | Limite | Aprovador |
|---|---|---|---|---|
| Ativo de laboratório identificado | Revisão de configuração | Horário combinado | Somente leitura | Proprietário do lab |

Use a matriz como controle operacional, não como licença para executar métodos não listados. Revise e obtenha nova aprovação ao mudar qualquer coluna.
