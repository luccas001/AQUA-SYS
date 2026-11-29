# 🌊 AQUA SYS | 

### 🐠 Gestão da Qualidade da Água e Bem-estar Animal em Aquários

<p align="center">
  🪸 🐬 🦈 🐢 🐙 🪼
</p>

## 🌎 Sobre o Projeto

Este projeto apresenta uma análise exploratória e diagnóstica de dados aplicada à gestão de um aquário moderno, conectando indicadores ambientais, operacionais, veterinários e de visitação.

A proposta é investigar como fatores como temperatura, oxigenação da água, qualidade ambiental e fluxo de visitantes podem influenciar o bem-estar da fauna marinha e a segurança dos ecossistemas.

**Objetivo principal:** transformar dados em informações estratégicas para apoiar decisões, prevenir situações de risco e melhorar a experiência dos visitantes sem comprometer o equilíbrio biológico dos tanques.

---

## 🎯 Objetivos da Análise

- 🫧 Monitorar os indicadores físico-químicos da água.
- 🦈 Identificar condições ambientais associadas ao estresse animal.
- 🐠 Investigar a relação entre temperatura e oxigênio dissolvido.
- 🔊 Avaliar os impactos do fluxo de visitantes e da poluição sonora.
- 🩺 Relacionar ocorrências veterinárias às condições ambientais.
- 🪸 Identificar possíveis riscos e oportunidades de melhoria operacional.

---

## 🗂️ Bases de Dados

O projeto trabalha com quatro conjuntos de dados:

| Base | Informações analisadas |
|---|---|
| 💧 `qualidade_agua.csv` | Temperatura, oxigênio dissolvido, pH, salinidade, amônia, turbidez e filtragem. |
| 👥 `visitacao_diaria.csv` | Volume de visitantes, ruído, temperatura externa, alimentação e receita. |
| 🐬 `tanques_recintos.json` | Biomas, capacidade, espécies e limites ambientais de segurança. |
| 🩺 `ocorrencias_veterinarias.json` | Incidentes, sintomas, estresse, gravidade e condutas veterinárias. |

---

## 📊 Principais Análises e Insights

### 🫧 1. Temperatura x Oxigenação
Análise da relação entre o aumento da temperatura da água e a redução do oxigênio dissolvido, com atenção especial ao Tanque de Tubarões (`TQ-01-TUBARAO`).

### 🔊 2. Visitação x Poluição Sonora
Identificação de uma correlação de **0,99** entre o volume de visitantes nos finais de semana e o aumento do ruído ambiente, indicando uma possível fonte de estresse para a fauna.

### 🦈 3. Segurança Biológica
Utilização de boxplots interativos para comparar os níveis de oxigênio dissolvido entre os tanques, considerando a referência de segurança de 6,0 mg/L.

### 🩺 4. Ocorrências Veterinárias
Investigação de possíveis associações entre condições ambientais, índices de estresse e registros de incidentes veterinários.

---

## 🛠️ Tecnologias e Ferramentas

| Tecnologia | Aplicação |
|---|---|
| 🐍 Python 3 | Linguagem de programação |
| 🐼 Pandas | Manipulação e análise de dados |
| 🔢 NumPy | Operações numéricas |
| 📊 Matplotlib | Visualização estática |
| 🎨 Seaborn | Análise gráfica e estatística |
| 📈 Plotly | Visualizações interativas |

---

## 🔬 Competências Desenvolvidas

- Análise Exploratória de Dados (EDA).
- Análise diagnóstica e correlação entre variáveis.
- Limpeza, organização e manipulação de dados.
- Análise de indicadores e identificação de padrões.
- Visualização de dados e construção de gráficos.
- Interpretação de resultados para apoio à tomada de decisão.

---

## 🚀 Como Executar o Projeto

**1. Clone o repositório**

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
```

**2. Acesse a pasta do projeto**

```bash
cd NOME_DO_REPOSITORIO
```

**3. Instale as bibliotecas necessárias**

```bash
pip install pandas numpy matplotlib seaborn plotly
```

**4. Execute a análise**

Abra o notebook ou script principal do projeto em seu ambiente Python e execute as etapas de análise.

---

## 🌊 Impacto Esperado

A análise busca demonstrar como a Ciência de Dados pode contribuir para a conservação da vida marinha, auxiliando no monitoramento ambiental, na prevenção de riscos e na melhoria da gestão de aquários.

**Mais do que analisar números, o objetivo é transformar dados em decisões que ajudem a preservar vidas marinhas.**

<p align="center">
  🐠 🪸 🌊 <strong>Data for Ocean Life.</strong> 🌊 🪸 🐠
</p>

---

<p align="center">
  Desenvolvido como projeto de estudo e portfólio em <strong>Análise de Dados</strong>.
</p>
