# 🔐 Projeto de Análise de Dados: Cibersegurança Orientada por Dados

## 📌 Contexto do Projeto
Este projeto tem como objetivo aplicar **Análise de Dados e Business Intelligence** para apoiar equipes de cibersegurança na identificação, priorização e monitoramento de incidentes críticos.

Os dados utilizados são **fictícios**, simulando um cenário real de chamados, logs de vulnerabilidades, usuários e registros de incidentes, permitindo a aplicação prática de técnicas analíticas utilizadas no mercado.

---

## 🎯 Objetivo de Negócio
Ajudar o time de cibersegurança a:
- Identificar incidentes recorrentes
- Priorizar problemas críticos
- Detectar padrões de comportamento suspeitos
- Apoiar decisões estratégicas por meio de dados confiáveis e visualizações claras

---

## 🧩 Desafio Enfrentado
O principal desafio foi lidar com **múltiplas fontes de dados desconectadas**, com estruturas diferentes e inconsistências, dificultando a análise integrada dos incidentes.

Foi necessário:
- Organizar e padronizar dados
- Correlacionar chamados com logs de vulnerabilidades
- Classificar incidentes por criticidade
- Transformar dados brutos em insights estratégicos

---

## 🔄 Processo de ETL e Análise em Python
A primeira etapa do projeto foi realizada em **Python**, utilizando Jupyter Notebook no VS Code.

### Etapas realizadas:
- Importação de dados (CSV, Excel e TXT)
- Tratamento de exceções na carga dos arquivos
- Padronização e renomeação de colunas
- Conversão de campos de data para `datetime`
- Tratamento de valores nulos com `fillna`
- Unificação de bases utilizando `merge`
- Consolidação de dados redundantes
- Análise exploratória (EDA)
- Criação de visualizações iniciais com Matplotlib e Seaborn

Essa etapa permitiu validar a qualidade dos dados e identificar padrões antes da construção dos dashboards.

---

## 📊 Visualização e BI no Power BI
Após o tratamento e consolidação dos dados em Python, as bases foram exportadas e utilizadas no **Power BI** para construção de painéis analíticos.

No Power BI, foram desenvolvidos:
- Relacionamentos entre tabelas
- Medidas e métricas analíticas
- KPIs de incidentes e criticidade
- Dashboards interativos
- Análises temporais e categóricas
- Filtros dinâmicos e drill down

O foco foi criar um **painel de monitoramento** que facilitasse a leitura dos dados e apoiasse decisões rápidas e estratégicas.

---

## 🛠️ Ferramentas Utilizadas
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook
- VS Code
- Power BI
- Excel (apoio ao fluxo de dados)

---

## 📈 Resultado Final
O resultado é um fluxo completo de **análise orientada a dados**, desde a ingestão e tratamento até a entrega de dashboards estratégicos.

O projeto demonstra como **Business Intelligence aplicado à cibersegurança** pode transformar dados operacionais em inteligência analítica, apoiando a prevenção de riscos e a priorização eficiente de incidentes.

---

## 📁 Estrutura do Repositório
- `notebooks/` → Análise e tratamento dos dados em Python
- `data/` → Bases de dados fictícias utilizadas no projeto
- `dashboard/` → Arquivos do Power BI
- `README.md` → Documentação do projeto
