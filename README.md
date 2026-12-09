# 🛢️ Ecopetrol S.A. — Dashboard Executivo de Produção Operacional (1T 2015 – 1T 2026)

Projeto end-to-end de Business Intelligence desenvolvido a partir de dados públicos de produção operacional da **Ecopetrol S.A.**, consolidando mais de uma década de série histórica trimestral (**1T 2015 a 1T 2026**) em um portal executivo interativo para análise de volume, mix energético (Crudo vs. Gás Natural) e desempenho regional de 42 ativos.

[![Power BI Dashboard](https://img.shields.io/badge/📊_Acessar_Dashboard_Interativo-Power_BI_Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiNDdhMGE2ZWEtNTQzZS00MTgwLTg2YWEtNmQyZWJkMTRhMzY4IiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

---

## 🎯 Contexto & Problema de Negócio

Em operações de Óleo & Gás com dezenas de campos e ativos distribuídos em múltiplas regiões, acompanhar apenas o volume consolidado esconde riscos de concentração e declínio natural de campos maduros.

Este projeto foi estruturado para responder a perguntas críticas de gestão operacional:
* Como a produção líquida atual (**KBOEPD**) se posiciona frente à média histórica e ao recorde operacional da companhia?
* Qual foi a contribuição exata de **Crudo** e **Gás Natural** na variação de curto prazo (**QoQ**)?
* Quais regiões concentram **80% da produção (Pareto 80/20)** e quais ativos específicos estão em **Alto Rendimento**, **Estáveis**, em **Declínio** ou **Inativos** frente ao seu pico histórico?

---

## 🏗️ Arquitetura da Solução

```mermaid
flowchart LR
    A[Dados Públicos<br/>Ecopetrol S.A.<br/>1T 2015 – 1T 2026] --> B[Python + Pandas<br/>Limpeza, Padronização<br/>e Estruturação]
    B --> C[Power BI Desktop<br/>Modelagem Dimensional<br/>e Medidas DAX]
    D[Figma<br/>UI/UX & Layout<br/>Corporativo] --> C
    C --> E[Power BI Service<br/>Portal Executivo<br/>Interativo]
```

* **Extração & Tratamento (Python / Pandas):** Limpeza, padronização de séries trimestrais e estruturação das bases de produção consolidada e detalhamento por ativo/região.
* **Modelagem & Inteligência Analítica (DAX):**
  * Indicadores temporais de **YoY** (*Year-over-Year*), **QoQ** (*Quarter-over-Quarter*) e **YTD** (*Year-to-Date*).
  * Curva acumulada de **Pareto 80/20** com linha de referência dinâmica.
  * **Classificação Dinâmica de Estado Operacional** baseada na relação entre a produção atual e o pico histórico de cada ativo (`% del Pico`):
    * 🟢 **Alto Rend.:** $\ge 80\%$ do pico histórico
    * 🟡 **Estável:** entre $50\%$ e $79\%$ do pico histórico
    * 🟠 **Declínio:** $< 50\%$ do pico histórico
    * ⚫ **Inativo:** $0\text{ KBOEPD}$ no período selecionado
* **Design UI/UX (Figma):** Interface executiva alinhada à identidade visual corporativa, com navegação estilo portal web e alta legibilidade.

---

## 📊 Visão Executiva do Dashboard

### 1. Portal de Entrada (Capa)
Tela inicial de navegação executiva estruturada como portal operacional, dando acesso direto às análises de *Producción Consolidada*, *Desempeño Regional* e *Documentación / Glosario*.

<p align="center">
  <img src="./capa.png" alt="Capa Portal Operativo - Ecopetrol" width="850"/>
</p>

### 2. Producción Consolidada
Monitoramento da produção líquida total, comparativo com o recorde histórico, ritmo trimestral (**QoQ** dos últimos 12 trimestres), evolução anual do mix **Crudo vs. Gás Natural**, acumulado **YTD** e gráfico de ponte (*Waterfall*) decompondo a variação entre 4T25 e 1T26.

<p align="center">
  <img src="./producao_consolidada.png" alt="Tela Producción Consolidada - Ecopetrol" width="850"/>
</p>

### 3. Desempeño Regional & Matriz de Ativos
Análise de concentração via **Pareto 80/20**, ranking de crescimento e contração anual (**YoY %**) por região e matriz hierárquica de **42 ativos** com semáforo dinâmico de *Estado Operacional* frente ao pico histórico.

<p align="center">
  <img src="./desempenho_regional.png" alt="Tela Desempeño Regional - Ecopetrol" width="850"/>
</p>

### 4. Documentação Técnica & Glossário
Camada de governança e *Data Literacy* detalhando cobertura temporal, arquitetura, regras de negócio do semáforo operacional, aviso legal de projeto independente e glossário de siglas técnicas (**KBOEPD, YoY, QoQ, YTD, Pareto 80/20 e Waterfall**).

<p align="center">
  <img src="./documentacao_glossario.jpg" alt="Tela Documentação Técnica e Glossário - Ecopetrol" width="850"/>
</p>

---

## 💡 Principais Insights de Negócio

* **Forte Aceleração de Curto Prazo e Proximidade do Recorde:** No **1T 2026**, a produção líquida atingiu **680,48 KBOEPD** (**+7,32% QoQ** vs. 4T25 e **+5,57% YoY** vs. 1T25), ficando a apenas **3,62 KBOEPD** do recorde histórico registrado no 3T20 (**684,10 KBOEPD**) e **+8,95%** acima da média trimestral (**624,56 KBOEPD**).
* **Motor do Crescimento Trimestral (Waterfall):** O salto de **634 para 680 KBOEPD** entre o 4T25 e o 1T26 foi impulsionado majoritariamente por **Crudo (+38 KBOEPD)**, complementado por **Gás Natural (+9 KBOEPD)**, mantendo o mix em **80% Crudo / 20% Gás Natural**.
* **Alta Concentração Regional (Pareto 80/20):** Apenas **5 regiões** (*Orinoquía, Operación Asociada, Oriente, Piedemonte e Central*) concentram **85,69%** do volume histórico acumulado, com a **Região Orinoquía** liderando com **28,85%** do mix total.
* **Desempenho Divergente por Região e Ativo:** Dos **42 ativos mapeados**, **32** operavam com produção ativa no último trimestre (**725,25 KBOEPD** no portfólio regional). Enquanto **Região Sur (+14,80% YoY)**, **Ecopetrol America LLC (+10,07%)** e ativos como **CPO-09 (+33,49%, 100% do pico)** e **Caño Sur (97,05% do pico)** puxam o alto rendimento, regiões maduras como **Piedemonte (-12,87% YoY)** exigem atenção com campos em declínio (*Cusiana* e *Recetor*).

---

## 🧰 Tecnologias Utilizadas

* **ETL & Tratamento:** Python (Pandas)
* **Análise & Modelagem:** Power BI Desktop, DAX (`YoY`, `QoQ`, `YTD`, Pareto 80/20, regras dinâmicas de pico histórico)
* **Design UI/UX:** Figma Desktop
* **Publicação & Governança:** Power BI Service, Documentação Técnica & Glossário de Negócio

---

## ⚠️ Aviso Legal

*A marca e o logotipo pertencem exclusivamente à Ecopetrol S.A. Este dashboard é um projeto independente desenvolvido para fins de portfólio profissional a partir de dados públicos, não representando informes oficiais nem vínculo institucional com a companhia.*

---

## 📫 Contato

Desenvolvido por **Giner Andres Lozano** — Analista de Dados & BI.  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giner-andres)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:giner1895@gmail.com)
