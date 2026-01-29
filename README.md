# Análise de Dados de Hospedagem e Disponibilidade

Este notebook Jupyter/Colab realiza o carregamento, limpeza e pré-processamento de dois conjuntos de dados relacionados a hospedagens: `dados_hospedagem.json` e `moveis_disponiveis.json`. O objetivo principal é preparar esses dados para futuras análises ou modelagem.

## Conteúdo do Notebook

O notebook está dividido nas seguintes seções:

1.  **Importação de Bibliotecas**: Carrega as bibliotecas necessárias, como `pandas` e `numpy`.
2.  **Montagem do Google Drive**: Conecta o ambiente Colab ao Google Drive para acessar os arquivos de dados.
3.  **Carregamento e Normalização de `dados_hospedagem.json`**:
    *   O arquivo `dados_hospedagem.json` é carregado.
    *   A coluna `info_moveis`, que contém dados aninhados, é normalizada usando `json_normalize` para expandir dicionários em colunas separadas.
    *   Colunas com listas (a partir da quarta coluna) são expandidas usando `explode` para que cada item da lista se torne uma nova linha, garantindo que cada observação seja atômica.
    *   O índice do DataFrame é resetado após a operação `explode`.
4.  **Verificação de Tipos de Dados e Conversão - `data_hospedagem`**:
    *   Verifica os tipos de dados iniciais com `info()`.
    *   Converte colunas numéricas (como `max_hospedes`, `quantidade_banheiros`, `quantidade_quartos`, `quantidade_camas`) para o tipo `int64`.
    *   Converte a coluna `avaliacao_geral` para o tipo `float64`.
    *   Limpa e converte as colunas `preco`, `taxa_deposito` e `taxa_limpeza` de strings monetárias para `float64`, removendo símbolos de moeda e vírgulas.
5.  **Limpeza e Processamento de Texto - `data_hospedagem`**:
    *   Converte as colunas `descricao_local` e `descricao_vizinhanca` para letras minúsculas.
    *   Remove caracteres não alfanuméricos (exceto apóstrofos e hífens) e hífens isolados nessas colunas.
    *   Divide o texto das colunas `descricao_local` e `descricao_vizinhanca` em listas de palavras.
    *   Remove chaves e aspas da coluna `comodidades` e a divide em listas de strings, separadas por vírgula.
6.  **Carregamento e Limpeza de `moveis_disponiveis.json`**:
    *   O arquivo `moveis_disponiveis.json` é carregado.
    *   A coluna `data` é convertida para o tipo `datetime`.
    *   A coluna `preco` é limpa, removendo símbolos de moeda e vírgulas, e convertida para `float`.
    *   Valores `None` na coluna `preco` são preenchidos com `0.0`.

## Como Usar

1.  Faça o upload dos arquivos `dados_hospedagem.json` e `moveis_disponiveis.json` para o seu Google Drive, preferencialmente na pasta `MyDrive`.
2.  Abra este notebook no Google Colab.
3.  Execute as células sequencialmente para replicar o processo de carregamento e limpeza de dados.

## Requisitos

*   Pandas
*   Numpy

Essas bibliotecas são padrão no ambiente Colab, portanto, nenhuma instalação adicional é normalmente necessária.
