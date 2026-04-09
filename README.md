# 📊 Análise de Vendas e Logística

## 📁 Fonte dos Dados

Os dados utilizados neste projeto foram obtidos de uma fonte pública.

Fonte: www.kaggle.com/datasets/joocarlosjr/e-commerce-analytics-dataset-brazil/data?utm_source=chatgpt.com&select=DIM_Delivery.csv

Os dados foram utilizados apenas para fins educacionais e de aprendizado em análise de dados.

## 📁 Dados

Os dados utilizados neste projeto estão divididos em:

- 📂 dados_brutos: contém os dados originais, sem tratamento
- 📂 dados_tratados: contém os dados após limpeza e padronização


## 📌 Objetivo

Realizar análise de dados de um e-commerce com foco em vendas, entregas e comportamento de clientes, identificando problemas e oportunidades de melhoria.

---

## 🧹 Limpeza e Tratamento de Dados

### DIM_Customer

A base apresentava problemas de codificação, com caracteres especiais no lugar de letras acentuadas (ex: "Ã£", "Ã§").
Foi realizada a padronização e correção dos textos para garantir a qualidade da análise.

💡 Insight:
Problemas de encoding podem comprometer análises, principalmente em dados textuais. A correção garantiu consistência nos dados.

---

### DIM_Delivery

A base apresentou inconsistências na formatação de datas e valores monetários. Após tratamento, foi possível realizar análises de atraso nas entregas.

💡 Insights:

* 24% dos pedidos chegam atrasados
* Desses, 8,5% são entregas no mesmo dia
* O frete dessas entregas é, em média, 47% mais caro

➡️ Mesmo pagando mais caro, os clientes continuam recebendo pedidos atrasados na mesma proporção.

---

### DIM_Products

A base apresentava erros na formatação de valores, corrigidos para padrão monetário.

💡 Insight:
Erros de formatação podem gerar análises incorretas e decisões equivocadas.

---

### DIM_Shopping

* Correção de valores monetários
* Criação de novas métricas:

  * Valor total por pedido (preço x quantidade)
  * Valor total potencial de faturamento

💡 Insights:

* Produto mais requisitado: Fone de ouvido sem fio QCY T27 (categoria: acessórios)
* Produto com maior potencial de faturamento: Acer Notebook Gamer Nitro (categoria: informática)

---

### FACT_Orders

* Ajuste da coluna de desconto (convertido para porcentagem)
* Correção de valores monetários (total e subtotal)

💡 Insights:

* Aproximadamente 25% dos pedidos são cancelados
* Cerca de 24% das vendas são confirmadas

---

## 📊 Conclusões Gerais

A análise revelou problemas importantes no processo logístico e operacional:

* Alta taxa de atraso nas entregas (24%)
* Fretes mais caros não garantem melhor desempenho
* Taxa elevada de cancelamentos (~25%)
* Possíveis falhas no fluxo de pedidos e confirmação

---

## 🛠️ Ferramentas Utilizadas

* Excel
* Fórmulas (SOMA, SUBSTITUIR, etc.)
* Tabelas auxiliares
