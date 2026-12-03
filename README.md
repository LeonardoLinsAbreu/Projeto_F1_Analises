# Projeto F1 — Análise de dados com Power BI

Desenvolvi este projeto de portfólio para explorar o histórico da Fórmula 1 da **temporada** até a **volta individual**, passando pelo resultado de cada corrida. No dashboard, consigo acompanhar a disputa pelo campeonato, comparar dois pilotos etapa por etapa e investigar o ritmo de cada um dentro de um GP.

O projeto reúne tratamento de dados no **Power Query (M)**, modelagem de tabelas e relacionamentos, medidas em **DAX** e um relatório interativo no **Power BI Desktop**. Salvei o trabalho no formato PBIP para deixar as definições do relatório e do modelo disponíveis para leitura e versionamento.

[Abrir o arquivo do projeto](./Projeto_F1.pbip) · [Ver o modelo semântico](./Projeto_F1.SemanticModel/definition/) · [Ver as capturas](#páginas-do-relatório)

## Um Recorte do Dashboard

No duelo da temporada de **2021**, selecionei Lewis Hamilton como piloto A e Max Verstappen como piloto B. Os cartões mostram **387,50 pontos** para Hamilton e **395,50** para Verstappen. A diferença aparece como **−8,00** porque a medida calcula os pontos de A menos os de B. A curva mostra como os pontos se acumularam ao longo do ano, e a tabela permite conferir a ordem de chegada e a melhor volta de cada piloto por GP.

![Duelo entre Hamilton e Verstappen em 2021, com pontos acumulados e resultados por corrida](./Imagens/4.Imagem_Página_Duelo.png)

## Fonte e Tratamento dos Dados

Usei a base histórica de Rohan Rao, com temporadas de **1950 a 2024**. Trabalhei com arquivos de temporadas, corridas, circuitos, pilotos e equipes, além dos resultados de GPs e sprints, das classificações do campeonato e dos registros volta a volta. [Formula 1 World Championship no Kaggle](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)

No Power Query, tratei o marcador de ausência `\N` como nulo nos campos pertinentes e defini os tipos de identificadores, datas e valores numéricos. Usei a localidade `en-US` na conversão das colunas com ponto decimal. Também montei o nome completo dos pilotos e criei um campo de exibição para padronizar a grafia de **São Paulo Grand Prix** a partir de 2021, preservando a coluna original.

Nos tempos de volta, converti os milissegundos da fonte em segundos para os cálculos. Nos visuais que pedem a leitura de um tempo individual, usei o formato de corrida, como `1:12.345`.

## Modelagem e Medidas

Organizei o modelo em torno dos identificadores de corrida, piloto e equipe. O vínculo entre temporada e corrida dá contexto aos filtros. Os resultados de GP, as sprints e os tempos de volta ficam em tabelas separadas porque cada uma representa registros diferentes. Um piloto pode ter várias voltas registradas no mesmo GP, e uma corrida aparece em várias linhas da tabela de resultados. Por isso, para contar GPs disputados, usei os identificadores distintos de corrida.

```dax
Corridas Disputadas =
    DISTINCTCOUNT(Resultados[CorridaID])
```

| Indicadores | Critérios que usei |
| --- | --- |
| **Classificação final e campeões** | Localizo a última corrida da temporada selecionada e consulto a classificação registrada naquela etapa. Para a evolução do campeonato, leio o acumulado de cada etapa. |
| **Saldo de posições no GP** | Subtraio a posição de chegada da posição de largada, quando ambas são válidas. Um piloto que larga em oitavo e chega em quinto tem saldo de +3. |
| **Duelo por GP** | Uso seletores independentes para A e B e aplico cada escolha às medidas com `TREATAS`. Para contar confrontos comparáveis, exijo que os dois tenham ordem de chegada registrada naquele GP. |
| **Ritmo e consistência** | Uso a mediana como medida do ritmo típico e o intervalo interquartil (P75 − P25) como medida de variação. Excluo a primeira volta e tempos iguais ou inferiores a zero e exijo pelo menos dez voltas válidas para calcular esses indicadores. |
| **Participação nos pontos da equipe** | Divido os pontos do piloto em GPs e sprints pelo total da equipe no recorte selecionado, retirando apenas o filtro de piloto no denominador. |

Para as cores, associei cada construtor à sua cor no catálogo de 212 equipes. A pasta de apoio também reúne o histórico de pilotos por equipe, a referência por temporada e arquivos de conferência para casos em que houve mais de um vínculo. O modelo lê o catálogo principal. [Ver o catálogo e os CSVs auxiliares](./CSVs_Cores_Equipes_F1/LEIA_ME.md)

## Páginas do Relatório

Organizei o painel com uma página inicial de navegação e seis páginas de análise.

| Páginas | Perguntas que cada página ajuda a responder |
| --- | --- |
| **01 · Temporada** | Quem venceu os campeonatos e como os pontos evoluíram a cada etapa? |
| **02 · Raio-X de Corridas** | Como terminou o GP ou a sprint, quem ganhou posições e como a corrida se desenrolou volta a volta? |
| **03 · Perfil dos Pilotos** | Como evoluíram os resultados de um piloto ao longo da carreira e por quais equipes ele passou? |
| **04 · Duelo de Pilotos** | Quem ficou à frente em cada GP e como os dois pilotos se compararam ao longo da temporada? |
| **05 · Tempos de Volta** | Quem fez a melhor volta e quem combinou ritmo rápido com tempos mais consistentes? |
| **06 · Construtores** | Como as equipes se classificaram ao longo das temporadas e quanto cada piloto contribuiu para a pontuação? |

### Capturas do Dashboard

O [Duelo de Pilotos](#um-recorte-do-dashboard) está no exemplo acima. As outras cinco páginas estão nas seções a seguir.

<details>
<summary>01 · Temporada</summary>

![Análise da temporada de 2021, com calendário, classificações e evolução do campeonato](./Imagens/1.Imagem_Página_Análise.png)

Na captura de 2021, os títulos dos cartões **Sprints Disputadas** e **Pilotos Participantes** aparecem invertidos. Os valores correspondentes são **3 sprints** e **21 pilotos**.

</details>

<details>
<summary>02 · Raio-X de Corridas</summary>

![Classificação do GP, saldo de posições, pontos por equipe e evolução volta a volta](./Imagens/2.Imagem_Página_Raio-X.png)

</details>

<details>
<summary>03 · Perfil dos Pilotos</summary>

![Indicadores de carreira, histórico de equipes e resultados do piloto por temporada](./Imagens/3.Imagem_Página_Perfil_Piloto.png)

</details>

<details>
<summary>05 · Tempos de Volta</summary>

![Ritmo por volta, diferença para a melhor volta do GP e comparação de consistência](./Imagens/5.Imagem_Página_Tempos.png)

</details>

<details>
<summary>06 · Construtores</summary>

![Classificação por temporada, disputa pelo campeonato e contribuição dos pilotos nos pontos das equipes](./Imagens/6.Imagem_Página_Construtores.png)

</details>

## Como Interpretar os Resultados

- **A cobertura varia por época.** A base inclui a história do campeonato a partir de 1950, mas sprints e tempos de volta têm cobertura própria. Um campo vazio pode indicar que a sessão não ocorreu ou que o dado não está disponível.
- **Os totais históricos seguem os registros da base.** Ao comparar pontos entre temporadas, considere que os sistemas de pontuação mudaram ao longo do tempo.
- **Melhor volta e ritmo típico.** A melhor volta é um tempo isolado. Para descrever o ritmo típico, uso a mediana das voltas válidas. A dispersão observada também reflete condições de corrida, como tráfego, pneus e estratégias de parada.

## Estrutura e Execução

| Caminhos | Conteúdos |
| --- | --- |
| [`Projeto_F1.pbip`](./Projeto_F1.pbip) | Arquivo de entrada para abrir o projeto no Power BI Desktop. |
| [`Projeto_F1.Report/`](./Projeto_F1.Report/) | Páginas, visuais, filtros e recursos gráficos. |
| [`Projeto_F1.SemanticModel/`](./Projeto_F1.SemanticModel/) | Consultas, tabelas, relacionamentos e medidas em arquivos TMDL. |
| [`Imagens/`](./Imagens/) | Capturas das seis páginas de análise com os dados carregados. |
| [`CSVs_Cores_Equipes_F1/`](./CSVs_Cores_Equipes_F1/) | Catálogo de cores usado pelo modelo, arquivos auxiliares e documentação da paleta. |

1. Baixe ou clone o repositório. Abra `Projeto_F1.pbip` no **Power BI Desktop** com as pastas do relatório e do modelo ao lado.
2. Baixe os CSVs da base histórica no Kaggle. O arquivo [`Cores_Equipes.csv`](./CSVs_Cores_Equipes_F1/Cores_Equipes.csv) já vem na pasta `CSVs_Cores_Equipes_F1/`.
3. Em **Transformar dados**, edite a etapa **Fonte** das consultas para apontar para os caminhos dos arquivos no seu computador. Na consulta **Cores_Equipes**, aponte para o CSV incluído no repositório. Depois, selecione **Fechar e Aplicar** e atualize o relatório.

O repositório versiona as definições do projeto. Em uma cópia sem o cache local, o Power BI abre a estrutura do relatório e os dados são carregados pelas consultas após configurar as fontes. [Documentação do formato PBIP](https://learn.microsoft.com/pt-br/power-bi/developer/projects/projects-dataset)

## Autor

Leonardo Lins de Abreu Borges
