# Análise de Vendas - Superstore Dataset  

## Descrição do Projeto  
Este projeto realiza uma análise exploratória de dados (EDA) utilizando o **Superstore Sales Dataset**, um conjunto de dados amplamente usado em estudos de análise de negócios. O objetivo é explorar, tratar e visualizar os dados de vendas, identificando padrões, tendências e insights relevantes para apoiar decisões estratégicas.  

O projeto foi desenvolvido em **Python** com o uso de bibliotecas de análise de dados e visualização como **Pandas**, **NumPy**, **Matplotlib** e **Seaborn**, e documentado em **Jupyter Notebook** para melhor organização e clareza.  

---

## Estrutura do Repositório  

```
superstore-analysis/
│
├── data/
│   └── Sample - Superstore.csv
│
├── images/
│   ├── total_sales_by_category.png
│   ├── sales_trend_over_time.png
│   ├── discount_vs_profit.png
│   ├── distribution_shipping_days.png
│   ├── Correlation_matrix.png
│
├── notebooks/
│   └── Superstore_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

---

## Tecnologias Utilizadas  

- **Python 3.x**  
- **Jupyter Notebook**  
- **Pandas**  
- **NumPy**  
- **Matplotlib**  
- **Seaborn**  

---

## Etapas da Análise  

### 1. Importação e Contextualização  
- Apresentação do dataset e definição do problema.  
- Importação das bibliotecas necessárias.  

### 2. Exploração Inicial  
- Visualização das primeiras linhas do dataset.  
- Análise das variáveis disponíveis (dimensão, colunas, tipos de dados).  
- Verificação de valores ausentes e duplicados.  

### 3. Limpeza e Tratamento  
- Padronização de colunas.  
- Conversão de variáveis de datas.  
- Eliminação de inconsistências e registros duplicados.  

### 4. Análise Exploratória  
- Análise de vendas por **Categoria** e **Subcategoria**.  
- Identificação de produtos mais vendidos e mais lucrativos.  
- Estudo do desempenho por **Segmento de Clientes**.  
- Análise de **lucro por Estado/Região**.  
- Correlação entre variáveis numéricas.  

### 5. Visualizações e Insights  
Alguns gráficos foram gerados durante a análise(presentes na pasta image).

---

## Como Executar  

1. Clone o repositório:  
   ```bash
   git clone https://github.com/usuario/superstore-analysis.git
   cd superstore-analysis
   ```

2. Crie um ambiente virtual (opcional, mas recomendado):  
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows
   ```

3. Instale as dependências:  
   ```bash
   pip install -r requirements.txt
   ```

4. Abra o Jupyter Notebook:  
   ```bash
   jupyter notebook
   ```

5. Execute o arquivo `notebooks/Superstore_Analysis.ipynb`.  

---

## Autor  
**Eduardo Gonçalves Mendonça**