# Análise de Dados Demográficos com Pandas

Este projeto é uma solução para o desafio de análise de dados demográficos, parte dos exercícios de programação para ciência de dados. O script utiliza a biblioteca Pandas do Python para ler, processar e extrair informações estatísticas de um conjunto de dados extraído do banco de dados do Censo de 1994.

## 📜 Descrição do Projeto

O objetivo principal é utilizar o poder do Pandas para responder a uma série de perguntas sobre um conjunto de dados demográficos. O script carrega os dados de um arquivo `.csv` para um DataFrame do Pandas e, em seguida, aplica uma variedade de métodos de filtragem, agrupamento e cálculo para encontrar as respostas.

As perguntas abordam tópicos como distribuição racial, idade média por gênero, níveis de educação, correlação entre educação e renda, horas de trabalho e distribuição de renda por país.

## ✨ Perguntas Respondidas pelo Script

O script calcula e exibe as seguintes informações:

1.  **Contagem por Raça:** Quantas pessoas de cada raça estão representadas no conjunto de dados.
2.  **Idade Média dos Homens:** A idade média de todos os participantes do sexo masculino.
3.  **Percentual com Bacharelado:** A porcentagem de pessoas que possuem diploma de bacharel.
4.  **Renda e Educação Avançada:**
    - A porcentagem de pessoas com educação avançada (`Bachelors`, `Masters` ou `Doctorate`) que ganham mais de 50K por ano.
    - A porcentagem de pessoas sem educação avançada que ganham mais de 50K por ano.
5.  **Mínimo de Horas de Trabalho:** O número mínimo de horas que uma pessoa trabalha por semana.
6.  **Renda dos Trabalhadores Mínimos:** A porcentagem das pessoas que trabalham o número mínimo de horas e que ganham mais de 50K.
7.  **País com Maior Renda:** O país com a maior porcentagem de pessoas que ganham mais de 50K e qual é essa porcentagem.
8.  **Ocupação Popular na Índia:** A ocupação mais comum entre as pessoas que ganham mais de 50K na Índia.

## 🛠️ Tecnologias Utilizadas

-   **Python 3**
-   **Pandas**: A principal biblioteca utilizada para manipulação e análise dos dados.

## 🚀 Como Usar

### Pré-requisitos

Para executar este projeto, você precisa ter o Python 3 e a biblioteca Pandas instalada.

```bash
pip install pandas
```

### Estrutura dos Arquivos

-   `demographic_data_analyzer.py`: O script principal contendo a função `calculate_demographic_data()` que realiza toda a análise.
-   `adult.data.csv`: O arquivo com o conjunto de dados brutos.
-   `main.py`: Arquivo de desenvolvimento para testar a função e exibir os resultados.
-   `test_module.py`: Módulo com os testes unitários para validar a corretude das respostas.

### Execução

Para rodar o script e ver os resultados da análise no terminal, execute o seguinte comando:

```bash
python3 main.py
```
