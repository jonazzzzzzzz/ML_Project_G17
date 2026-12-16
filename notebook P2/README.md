# Projeto final de Machine Learning — Grupo 17

## Ordem de leitura e execução

1. `NB_0.ipynb` — contexto, resumo e resultados do projeto.
2. `NB_1_data_exploration.ipynb` — exploração dos ficheiros brutos.
3. `NB_2_preprocessing.ipynb` — regras de limpeza e preparação reutilizadas nos notebooks seguintes.
4. `NB_3_feature_selection.ipynb` — seleção de variáveis com divisões temporais.
5. `NB_4_modelling.ipynb` — comparação, otimização e receita escolhida.
6. `NB_6_open_ended.ipynb` — estudo do contributo do histórico de compras.
7. `NB_5_deployment.ipynb` — ajuste final e geração do CSV de submissão.

Executar os notebooks a partir da pasta `notebook P2/`, com as dependências de `../environment.yml` e os quatro CSVs originais em `../data/Raw/`. O NB3 executa o NB2 para reutilizar as suas definições; o NB4 executa o NB3. O NB5 executa o NB2 e lê a receita guardada pelo NB4 em `../output/phase2/nb4_model_recipe.json`.

## Avaliação e saída

As escolhas de variáveis, modelo, parâmetros e limiar usam três divisões cronológicas com uma margem de 90 dias. O período mais recente foi consultado para diagnóstico e não é apresentado como teste independente. O `test.csv` não tem rótulos e não participa em nenhum ajuste.

O NB5 produz `../output/phase2/ML_Group_17_Version02.csv`, com 986 IDs na ordem do ficheiro de teste e as colunas `ID` e `repeat_purchase_90d`. A versão 02 obteve **F1 público de 0,79012** no Kaggle; a versão 01 obteve **0,79506**. Estas pontuações públicas não substituem a validação temporal dos notebooks.

## Fluxograma

O [fluxograma da fase 2](../output/pdf/Fluxograma_Fase2_Grupo17.pdf) apresenta o percurso de NB1 a NB5, a submissão Kaggle e o NB6 como investigação paralela. A segunda página resume as decisões e limitações. Há também uma [versão PNG](../output/pdf/Fluxograma_Fase2_Grupo17.png) para inserir noutros documentos.
