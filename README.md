# Projeto 3 - Análise de Impacto da IA em Empregos (2030)

## 📋 Descrição do Projeto

Este projeto realiza uma análise de regressão linear múltipla (OLS) para prever salários médios com base em características profissionais, exposição à IA, probabilidade de automação e perfil de habilidades, utilizando o dataset "AI Impact on Jobs 2030".

## 🎯 Objetivo

Prever o salário médio (`Average_Salary`) a partir de características como experiência, escolaridade, exposição à IA, crescimento tecnológico, probabilidade de automação e perfil de habilidades, investigando quais fatores estão associados a salários maiores e como a automação/IA se relaciona com remuneração.

## 📊 Dataset

**Fonte**: [AI Impact on Jobs 2030 - Kaggle](https://www.kaggle.com/datasets/khushikyad001/ai-impact-on-jobs-2030)

O dataset contém **3.000 registros** com as seguintes variáveis:

### Variáveis Independentes (Features)

**Características Profissionais:**
- **Job_Title**: Título do cargo
- **Years_Experience**: Anos de experiência
- **Education_Level**: Nível de escolaridade (High School, Bachelor's, Master's, PhD)

**Fatores de IA e Tecnologia:**
- **AI_Exposure_Index**: Índice de exposição à IA (0-1)
- **Tech_Growth_Factor**: Fator de crescimento tecnológico
- **Automation_Probability_2030**: Probabilidade de automação até 2030 (0-1)
- **Risk_Category**: Categoria de risco (Low, Medium, High)

**Perfil de Habilidades:**
- **Skill_1 a Skill_10**: 10 habilidades diferentes (valores 0-1)

### Variável Dependente (Target)
- **Average_Salary**: Salário médio (transformado para log_salary)

## 🔧 Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **NumPy**: Computação numérica
- **Matplotlib & Seaborn**: Visualização de dados
- **Scikit-learn**: Divisão de dados e métricas
- **Statsmodels**: Regressão OLS e diagnósticos estatísticos
- **SciPy**: Testes estatísticos

## 📁 Estrutura do Projeto

```
Modelos_estatisticos - projeto_3/
│
├── datasets/
│   └── AI_Impact_on_Jobs_2030.csv    # Dataset original
│
├── Mod_estatisticos.ipynb            # Notebook principal
│
└── README.md                         # Este arquivo
```

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Executando o Notebook

1. Clone o repositório ou baixe os arquivos
2. Certifique-se de que o arquivo CSV está na pasta `datasets/`
3. Abra o Jupyter Notebook:
   ```bash
   jupyter notebook Mod_estatisticos.ipynb
   ```
4. Execute as células sequencialmente

## 📈 Metodologia

### 1. Processamento de Dados
- Carregamento do dataset
- Verificação de valores faltantes e tipos de dados
- Análise de outliers (IQR)
- Transformação logarítmica do salário para reduzir assimetria

### 2. Análise Descritiva
- Distribuição do salário (original e log-transformado)
- Contagens de variáveis categóricas (Education_Level, Risk_Category)
- Estatísticas descritivas de todas as variáveis

### 3. Análise de Correlação
- Matriz de correlação entre variáveis numéricas
- Análise específica: Salário vs Probabilidade de Automação
  - Correlação de Pearson
  - Correlação de Spearman
  - Visualização com regressão linear

### 4. Modelagem (OLS)
- **Variável alvo**: log_salary (log do salário médio)
- **Variáveis independentes**:
  - Years_Experience
  - AI_Exposure_Index
  - Tech_Growth_Factor
  - Automation_Probability_2030
  - Education_Level (one-hot encoding)
  - Skill_1 a Skill_10
- **Divisão**: 80% treino / 20% teste

### 5. Validação de Pressupostos
- **Linearidade**: Resíduos vs valores ajustados
- **Normalidade**: QQ-plot dos resíduos
- **Independência**: Teste Durbin-Watson
- **Homocedasticidade**: Teste Breusch-Pagan
- **Multicolinearidade**: VIF (Variance Inflation Factor)

### 6. Avaliação do Modelo
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² (Coefficient of Determination)
- Avaliação no espaço log e no salário original

## 📊 Resultados

### Análise de Correlação

**Salário vs Probabilidade de Automação:**
- **Pearson r**: -0.013 (p = 0.464)
- **Spearman rho**: -0.012 (p = 0.506)

**Interpretação**: Não há evidência estatística de correlação entre salário e probabilidade de automação neste dataset.

### Modelo de Regressão OLS

**Desempenho no Conjunto de Treino:**
- **R²**: 0.007
- **R² ajustado**: 0.000
- **F-statistic**: 0.9586 (p = 0.503)

**Desempenho no Conjunto de Teste:**

| Métrica | Log-Salary | Salário Original |
|---------|------------|------------------|
| RMSE | 0.4406 | 35,706.40 |
| MAE | 0.3753 | 30,810.11 |
| R² | 0.0043 | -0.0461 |

### Coeficientes Significativos

Apenas **Skill_10** apresentou significância estatística:
- **Coeficiente**: 0.0616 (p = 0.048)
- **Interpretação**: Aumento de 1 unidade em Skill_10 associado a ~6.2% de aumento no salário

**Observação**: Apesar da significância individual, o modelo global tem poder explicativo muito baixo.

### Validação de Pressupostos

**Durbin-Watson**: 2.055
- Interpretação: Não há evidência de autocorrelação nos resíduos

**Breusch-Pagan**: p = 0.346
- Interpretação: Não há evidência de heterocedasticidade

**VIF**: Valores entre 1.0 e 1.5
- Interpretação: Baixa multicolinearidade entre variáveis

## 🔍 Principais Descobertas

### 1. Baixo Poder Preditivo
O modelo explica apenas **0.7%** da variância do salário (R² = 0.007), indicando que as variáveis disponíveis têm pouca capacidade de prever o salário neste dataset.

### 2. Automação e Salário
Não foi encontrada relação significativa entre probabilidade de automação e salário médio, tanto na análise bivariada quanto no modelo multivariado.

### 3. Variáveis Não Significativas
- Anos de experiência
- Nível de escolaridade
- Exposição à IA
- Crescimento tecnológico
- Maioria das habilidades

Nenhuma dessas variáveis mostrou associação estatisticamente significativa com o salário após controlar pelas demais.

### 4. Pressupostos Atendidos
Apesar do baixo desempenho, o modelo atende aos pressupostos da regressão linear:
- Resíduos sem padrões sistemáticos
- Distribuição aproximadamente normal
- Variância constante
- Baixa multicolinearidade

## 📝 Interpretação e Limitações

### Interpretação dos Resultados

O **R² muito baixo** e o **teste F não significativo** (p = 0.503) sugerem que:
- As variáveis escolhidas têm pouca relação com o salário nesta base
- O dataset pode ter sido gerado com relações fracas ou quase aleatórias
- Outros fatores não capturados podem ser mais importantes para explicar salários

### Limitações do Modelo

1. **Poder Explicativo Limitado**: Modelo explica menos de 1% da variância
2. **Desempenho Preditivo Baixo**: R² negativo no teste indica performance pior que prever pela média
3. **Generalização**: Resultados específicos deste dataset podem não se aplicar a contextos reais

### Valor Didático

Apesar do baixo desempenho, o projeto cumpre objetivos educacionais ao demonstrar:
- Fluxo completo de análise de regressão
- Importância da validação de pressupostos
- Interpretação crítica de resultados
- Reconhecimento de limitações do modelo

## 🎓 Conclusões

Este projeto demonstrou a aplicação completa de regressão linear múltipla (OLS), incluindo:
- Processamento e análise exploratória de dados
- Análise de correlações
- Ajuste e avaliação do modelo
- Validação rigorosa de pressupostos estatísticos
- Interpretação crítica dos resultados

**Principais achados**:
- Não há evidência de relação entre probabilidade de automação e salário neste dataset
- O modelo tem poder preditivo muito limitado (R² ≈ 0.007)
- Pressupostos da regressão linear foram atendidos
- Resultados destacam a importância de avaliar criticamente a qualidade e adequação dos modelos

## 👨‍💻 Autor

Projeto desenvolvido por Lucas para fins de estudo e aprendizado.

## 📚 Fonte dos Dados

- **Kaggle**: [AI Impact on Jobs 2030](https://www.kaggle.com/datasets/khushikyad001/ai-impact-on-jobs-2030)

## 📄 Licença

Este projeto é de código aberto e está disponível para fins educacionais.

---

**Nota**: Este projeto demonstra que nem sempre modelos estatísticos produzem resultados com alto poder preditivo. A análise crítica e o reconhecimento de limitações são parte fundamental do processo científico.
