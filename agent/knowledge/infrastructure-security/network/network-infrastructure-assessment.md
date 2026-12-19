# Avaliação de segurança de redes e infraestrutura

Este guia orienta revisão defensiva de redes e infraestrutura próprias ou explicitamente autorizadas. A avaliação busca entender exposição e controles; não é autorização para explorar sistemas.

## Escopo

Defina os ativos exatos, responsáveis, ambiente, janela, ações permitidas e excluídas, limites de impacto e critérios de parada. Um endereço ou ativo próximo não entra no escopo por associação.

## Método

1. Entenda diagrama, inventário, finalidade e fluxos que devem existir.
2. Identifique fronteiras de confiança, caminhos administrativos e ativos críticos.
3. Revise regras e configurações por leitura, sempre dentro da autorização.
4. Compare o comportamento esperado com evidências disponíveis.
5. Faça apenas verificações de baixo impacto aprovadas.
6. Priorize achados por risco contextual e proponha remediação com reversão.

Prefira arquivos de configuração, documentação e logs sanitizados fornecidos pelo responsável. Não amplie descoberta para redes conectadas nem execute varreduras amplas.

## Evidências

Registre fonte, horário, ativo, política relevante e conclusão. Oculte credenciais, endereços e detalhes internos que não sejam necessários. Separe configuração observada de inferência sobre alcançabilidade.

Para mudanças, exija responsável, aprovação, janela e rollback. Se houver instabilidade ou acesso inesperado a dados, interrompa e escale.

## Modelo de zonas e fluxos

Organize os componentes por função e nível de confiança, como usuários, serviços de aplicação, dados e administração. Para cada fluxo esperado, registre origem, destino, finalidade, protocolo documentado, proprietário e justificativa. Uma regra sem proprietário ou finalidade clara merece revisão, mas não deve ser removida sem confirmar dependências.

Distinga plano de administração, tráfego de aplicação e telemetria. Caminhos de gestão devem ser restritos, autenticados e auditados. A segmentação reduz alcance, mas não substitui controles de identidade dentro do serviço.

## Avaliação por evidência

Classifique a evidência como:

- **Declarada:** arquitetura, política ou inventário aprovado.
- **Configurada:** regra ou parâmetro encontrado em fonte confiável.
- **Observada:** evento ou resultado em log autorizado.
- **Validada:** teste de baixo impacto aprovado no escopo.

Não transforme uma configuração declarada em prova de comportamento efetivo. Registre divergências e confiança.

## Priorização e remediação

Priorize exposição administrativa, serviços sem proprietário, fluxos amplos, versões sem suporte e ausência de auditoria conforme criticidade e impacto. Para cada recomendação, identifique dependências, dono, janela, validação e rollback; mudanças de rede podem interromper serviços legítimos.
