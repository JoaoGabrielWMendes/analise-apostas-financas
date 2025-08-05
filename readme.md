# 📊 DataScience - Análise de Apostas e Finanças  

Este projeto é um **notebook em Python (Colab)** que analisa dados de uma pesquisa sobre **hábitos de apostas, perfil socioeconômico e práticas financeiras**.  

## 📂 Estrutura do Projeto
- `DataScience.ipynb` → notebook principal com todo o processamento.  
- `dados.csv` → dataset original da pesquisa (não incluído no repositório por questões de privacidade).  
- `dados_sim.csv` → subconjunto de dados contendo apenas as respostas de quem já apostou.  

## ⚙️ Tecnologias Utilizadas
- **Python 3**  
- **Pandas** (manipulação de dados)  

## 📝 Etapas do Notebook
1. **Leitura do Dataset**  
   - Importação do arquivo `dados.csv` com Pandas.  

2. **Limpeza e Tratamento**  
   - Remoção de colunas irrelevantes (`Carimbo de data/hora`, `Endereço de e-mail`).  
   - Renomeação das colunas para nomes mais curtos e em padrão `snake_case`.  

3. **Filtragem de Apostas**  
   - Criação de um subconjunto `df_sim` contendo apenas quem respondeu **"Sim"** para *"Você aposta ou já apostou em jogos de azar?"*.  
   - Exportação do subconjunto para `dados_sim.csv`.  

4. **Transformação de Dados**  
   - Conversão de variáveis categóricas em valores numéricos:  
     - `quantas_pessoas_casa` → número inteiro (ex: "3 pessoas" → `3`).  
     - `classe_social` → renda aproximada em reais.  
   - Criação da coluna derivada `media_dinheiro_pessoa` = renda total ÷ pessoas na casa.  

5. **Análises Exploratórias**  
   - Cálculo da **média de dinheiro por pessoa na casa**.  
   - Identificação da **moda** (valor mais comum) entre os respondentes que sabem sua classe social.  

## 📊 Exemplo de Insights
- Quantidade média de pessoas por residência de apostadores.  
- Renda média por pessoa.  
- Relação entre classe social e frequência de apostas.  