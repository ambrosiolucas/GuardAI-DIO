# Escopo e laboratório para avaliação wireless

O escopo wireless precisa descrever tanto os ativos quanto o espaço físico e de rádio. Sinais podem atravessar paredes e alcançar dispositivos de vizinhos, portanto a autorização deve ser mais específica que uma faixa IP.

## Defina por escrito

- Proprietário e aprovador do ambiente, responsável técnico e contato de emergência.
- Local físico, período e SSIDs/BSSIDs, APs, controladoras e clientes de teste incluídos.
- Redes, canais, dependências e serviços excluídos, inclusive ambientes compartilhados e terceiros.
- Métodos permitidos: revisão de configuração, leitura de logs ou observação passiva especificamente aprovada.
- Proibição de interferência, desautenticação, quebra de senha, impersonação e coleta de dados de usuários.
- Limite de duração/coleta, retenção e descarte de evidências.
- Critério de parada, restauração e comunicação de comportamento inesperado.

Não deduza autorização por estar em uma rede privada, ter acesso físico ou possuir um dispositivo cliente.

## Laboratório controlado

Para aprendizagem, use access point próprio, SSID de teste, clientes dedicados e credenciais fictícias. Mantenha o ambiente separado da rede doméstica/corporativa e desative conexões compartilhadas que não sejam necessárias. Documente o que está ligado ao laboratório e como restaurar a configuração.

Faça primeiro uma revisão da configuração exportada. Se a hipótese puder ser respondida sem emissão de rádio ou captura, não faça teste ativo. Qualquer tráfego de teste deve ser previamente aprovado, limitado aos clientes do laboratório e executado em janela acordada.

## Critérios de parada

Interrompa se:

- Um AP, cliente, SSID ou serviço não estiver no inventário aprovado.
- Houver interferência, queda de conectividade ou impacto a pessoas/dispositivos fora do laboratório.
- Aparecer tráfego, identidade ou dado pessoal não previsto.
- A atividade exigir método não aprovado ou ampliar a área de cobertura.

Não tente localizar a origem de um sinal desconhecido por conta própria. Registre observação mínima e comunique o responsável.

## Matriz de autorização

| Ativo/local | Método permitido | Janela | Limite | Aprovador |
|---|---|---|---|---|
| Laboratório wireless identificado | Revisão de configuração e logs de teste | Horário combinado | Sem interação com redes vizinhas | Proprietário do laboratório |

Qualquer mudança de local, AP, SSID, método, horário ou limite exige nova confirmação antes de continuar.
