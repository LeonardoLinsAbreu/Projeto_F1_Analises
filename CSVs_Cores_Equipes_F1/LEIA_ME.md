# Cores de equipes — Projeto F1

## Resultado da conferência

- 212 construtores distintos no arquivo constructors.csv.
- 211 construtores com resultados de GPs; nenhum ID de construtor órfão.
- Eagle, ID 88, não tem resultados. Eagle-Climax e Eagle-Weslake são registros diferentes e foram mantidos.
- 861 pilotos, 26.759 registros de resultados e período 1950–2024.
- 3.553 associações piloto–temporada–construtor, em 3.211 combinações piloto–temporada.
- 312 combinações piloto–temporada incluem mais de uma equipe.
- 16 combinações piloto–GP têm mais de um construtor; ver arquivo de revisão.

## Natureza das cores

Todos os 212 construtores têm um código de cor e um tipo de paleta identificado.
As cores são uma proposta de identidade visual para o dashboard, não um inventário certificado das pinturas ou cores oficiais de todas as equipes de 1950 a 2024.
Há 156 escolhas visuais documentadas (incluindo variantes de uma família de nome) e 56 cores categóricas propostas, marcadas para revisão histórica. Nenhuma dessas classificações equivale a uma autenticação da cor pela equipe.
Por exemplo, McLaren tem laranja como referência visual em todas as suas temporadas: isso não significa que o carro de Hamilton em 2012 tivesse pintura laranja.
Construtores distintos continuam com IDs distintos, mesmo quando compartilham uma família visual ou uma cor. Duas equipes diferentes podem ter cores próximas ou iguais.
Se for necessário reproduzir as pinturas de cada época, o próximo trabalho será criar uma paleta documentada por ConstrutorID + Ano, com fontes para cada mudança. Essa pesquisa não foi simulada nesta entrega.

## Arquivos

| Arquivo | Uso |
|---|---|
| Cores_Equipes.csv | Importar no Power BI: catálogo com 212 IDs e cores |
| Visualizar_Paleta.html | Abrir no navegador para visualizar e filtrar as cores, sem internet |
| Medidas_Cores_Duelo.dax | Fórmulas para criar individualmente em Modelagem > Nova medida |
| Historico_Pilotos_Equipes.csv | Todas as associações piloto–ano–equipe com nomes e cores |
| Referencia_Anual_Pilotos.csv | Equipe de referência para cada piloto–ano, conforme regra abaixo |
| Multiplas_Equipes_no_Ano.csv | Pilotos–anos com mais de uma equipe |
| Revisao_Multiplos_Construtores_no_GP.csv | Casos históricos que precisam de revisão |

Os CSVs usam UTF-8 com BOM e delimitador ponto e vírgula.

## 1. Importar a tabela de cores

1. Extraia o ZIP para uma pasta no computador.
2. No Power BI: Página Inicial > Obter dados > Texto/CSV.
3. Selecione Cores_Equipes.csv.
4. Confira o delimitador ponto e vírgula e a codificação UTF-8 (65001).
5. Carregue com o nome exato Cores_Equipes.
6. ConstrutorID deve ser número inteiro; CorHEX deve ser texto.
7. Deixe Cores_Equipes sem relacionamentos. As medidas usam LOOKUPVALUE por ID. Remova somente conexões automáticas dessa nova tabela, caso apareçam.

Os outros CSVs servem para revisão e não precisam ser importados no modelo.

## 2. Criar as medidas de cor

Abra Medidas_Cores_Duelo.dax em um editor de texto. Crie uma medida por vez, na ordem, em Modelagem > Nova medida. O arquivo inteiro não deve ser colado como uma única medida.

Medidas 1 a 4:

1. ConstrutorID de Referência
2. Cor da Equipe de Referência
3. Cor do Piloto A
4. Cor do Piloto B

A busca usa o piloto selecionado e o ano. A equipe anual de referência é a que tem mais GPs com registro naquele ano. O desempate usa a participação mais recente. Se o empate persistir, o resultado fica vazio e a cor é cinza #94A3B8.
Há 11 combinações piloto–ano que permanecem ambíguas sob essa regra. Elas estão identificadas no CSV anual; não foi usado o maior ID como desempate artificial.
Os números representam GPs com registro, incluindo situações como não largada ou não classificação. Eles não são uma contagem certificada de largadas.

A cor anual fica estável durante o gráfico da temporada. Ela não muda a cada ponto da linha. As equipes reais de cada participação continuam preservadas nos dados de Resultados.

## 3. Aplicar nos gráficos existentes com séries A/B

Nos visuais em que o botão fx estiver disponível para cada série:

1. Selecione o gráfico e abra Formatar visual.
2. Em Linhas > Cor (ou Barras > Cores), escolha a série A.
3. Clique em fx, escolha Valor do campo e selecione Cor do Piloto A.
4. Repita para B com Cor do Piloto B.
5. Repita no outro gráfico, mantendo a mesma correspondência.

Uma cor digitada manualmente para a série A permanece vinculada à série. A troca automática precisa da medida no fx.

A disponibilidade do fx depende do visual, da versão do Power BI e da configuração de séries. Se ele não aparecer na configuração com duas medidas, use a estrutura de legenda da próxima seção. Se continuar indisponível, envie um print do painel de cores para verificar o caso; não há necessidade de alterar o CSV ou as regras de equipe.

## 4. Variante com nomes reais dos pilotos na legenda

Essa organização usa uma medida por gráfico e permite associar a cor ao piloto que está no contexto da legenda, conforme o suporte da sua versão ao fx.
Crie também as medidas 5 e 6 do arquivo DAX.

### Linhas

| Área | Campo |
|---|---|
| Eixo X | Corridas[Etapa] |
| Eixo Y | Pontos Acumulados no Campeonato |
| Legenda | Pilotos[Nome do Piloto] |
| Filtros neste visual | Mostrar Piloto do Duelo igual a 1 |

Remova desse gráfico as medidas Evolução de Pontos A/B; elas podem continuar existindo no modelo.
Em Linhas > Cor > Todas as séries > fx, use Valor do campo e a medida Cor da Equipe de Referência, quando essa opção estiver disponível.

### Barras agrupadas

| Área | Campo |
|---|---|
| Eixo Y | Indicadores_Duelo[Indicador] |
| Eixo X | Indicador do Duelo por Piloto |
| Legenda | Pilotos[Nome do Piloto] |
| Filtros neste visual | Mostrar Piloto do Duelo igual a 1 |

Remova desse gráfico as duas medidas Indicador do Piloto A/B dos campos do visual. Elas continuam no modelo e são reutilizadas pela nova medida.
Em Barras > Cores > fx, use Valor do campo e Cor da Equipe de Referência, quando disponível.

## 5. Deixar as trocas de equipe visíveis

Crie a medida 7, Equipes e Referência no Ano, e adicione às Dicas de ferramentas dos gráficos com nomes dos pilotos na legenda.
Para gráficos com duas medidas A/B, crie também as medidas 8 e 9 e adicione Equipes no Ano A e Equipes no Ano B às dicas de ferramentas.
O texto informa a equipe usada como referência e todas as equipes registradas no ano.
Para dois pilotos da mesma equipe, ou equipes com cores iguais, use estilos de linha e marcadores distintos. As opções de estilo por série estão em Formatar visual > Linhas. A automação de cor não implica automação de estilo de traço.

## Conferências para executar no Power BI

| Seleção | Equipe de referência esperada | Cor da proposta |
|---|---|---|
| Hamilton, 2012 | McLaren | #FF8000 |
| Hamilton, 2024 | Mercedes | #27F4D2 |
| Leclerc, 2018 | Sauber | #52E252 |
| Leclerc, 2024 | Ferrari | #E80020 |
| Gasly, 2019 | Red Bull; o tooltip também lista Toro Rosso | #3671C6 |

Confirme que a cor acompanha o piloto e o ano quando as seleções A e B são trocadas.
Em 2024, os indicadores já conferidos devem continuar iguais: Hamilton 223 pontos / 2 vitórias / 5 pódios; Leclerc 356 pontos / 3 vitórias / 13 pódios.

## Validação e limites

Conferidos por código: cobertura de todos os IDs, unicidade dos 212 construtores, formato dos códigos HEX, vínculos dos 861 pilotos, regra anual aplicada a todas as 3.211 combinações piloto–ano, casos de teste e integridade do ZIP.
Todas as cores têm contraste de pelo menos 3:1 sobre #171B24 para elementos gráficos. Isso não assegura distinção entre cores nem acessibilidade de textos sobre preenchimentos coloridos; por isso, mantenha nomes, tooltips e recursos de distinção das séries.
As fórmulas DAX foram preparadas para os nomes de tabelas e colunas compartilhados na conversa. Não foram executadas em uma instância do Power BI nem aplicadas ao PBIX local; a validação final das fórmulas e do fx acontece ao importá-las no relatório.

Fontes técnicas:
- https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-conditional-formatting-chart-line-legends
- https://learn.microsoft.com/en-us/dax/topn-function-dax
- https://learn.microsoft.com/en-us/dax/calculatetable-function-dax
- https://learn.microsoft.com/en-us/dax/treatas-function-dax
- https://learn.microsoft.com/en-us/dax/lookupvalue-function-dax
