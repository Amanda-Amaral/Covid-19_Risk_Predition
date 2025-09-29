# COVID-19 Risk Prediction Model

## Descrição
Modelo de machine learning para predição do risco de hospitalização por COVID-19 baseado em fatores sociodemográficos, ambientais e de saúde pública.

## Dataset
**Fonte**: [COVID-19 Unified Dataset (Johns Hopkins CSSE)](https://github.com/CSSEGISandData/COVID-19_Unified-Dataset)
- **Amostras**: 174 regiões com dados completos (de 16.394 originais)
- **Features**: 31 variáveis selecionadas por votação entre múltiplos métodos
- **Target**: Risk_High (proporção da população com risco elevado)

### Principais Variáveis
- **Doenças**: COPD, CVD, Diabetes, Hipertensão, Obesidade, Tabagismo, HIV
- **Qualidade do Ar**: PM2.5, NO2 (ponderados por população)
- **Acesso à Saúde**: Tempo até cidade, hospital (motorizado/caminhando)
- **Demografia**: População 65+, densidade populacional, proporção por sexo

## Metodologia

### Pipeline de Pré-processamento
- Imputação de valores ausentes (mediana)
- Padronização com StandardScaler
- Seleção de features por votação (4 métodos)
- Prevenção de vazamento de dados

### Modelos Testados
1. **Baseline**: DummyRegressor (média)
2. **Random Forest**: Ensemble de árvores
3. **Gradient Boosting**: Boosting sequencial
4. **Ridge Regression**: Regressão regularizada
5. **Voting Regressor**: Ensemble final

### Otimização
- GridSearchCV para hiperparâmetros
- Validação cruzada 5-fold
- Comparação sistemática padrão vs otimizado

## Resultados

| Modelo | R² | RMSE | Status |
|--------|----|----- |--------|
| Random Forest | 0.8736 | 0.005344 | **Melhor Individual** |
| Gradient Boosting | 0.8394 | 0.006024 | Padrão mantido |
| Ridge | 0.8152 | 0.006460 | Otimizado |
| Voting Ensemble | 0.8627 | 0.005568 | Ensemble |
| Baseline | -0.0015 | 0.015040 | Referência |

**Melhoria vs Baseline**: +87% R², -64% RMSE

## Principais Features Selecionadas
1. WorldPop_65 (4/4 votos)
2. Hypertension_F (3/4 votos)
3. Hypertension_M (3/4 votos)
4. Hypertension (2/4 votos)
5. Obesity (2/4 votos)

## Limitações

### Dados
- Apenas 1% dos dados originais tinham target válido
- Possível viés de seleção por países/regiões
- Dados estáticos não capturam evolução temporal

### Modelagem
- Amostra pequena (174 observações)
- Validação limitada a dados históricos
- Não testou interações complexas

### Generalização
- Performance pode variar entre populações
- Necessário revalidação para novas variantes
- Fatores externos não considerados

## Estrutura do Projeto
```
├── COVID_Risk_MVP_ML_Analytics.ipynb    # Notebook principal
├── data/                                # Dados (não versionados)
├── results/                            # Gráficos e métricas
└── README.md                           # Este arquivo
```

## Requisitos
```python
pandas>=1.5.0
numpy>=1.21.0
scikit-learn>=1.2.0
matplotlib>=3.5.0
seaborn>=0.11.0
scipy>=1.9.0
```

## Como Usar

### 1. Instalação
```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy
```

### 2. Execução
```python
# Carregar notebook
jupyter notebook COVID_Risk_MVP_ML_Analytics.ipynb

# Ou executar diretamente
python -c "exec(open('COVID_Risk_MVP_ML_Analytics.ipynb').read())"
```

### 3. Predição Nova
```python
# Exemplo de uso do modelo treinado
model = modelos_finais['Random Forest (Final)']
risk_prediction = model.predict(new_data_processed)
```

## Recomendações para Produção

### Melhorias Prioritárias
- [ ] Coletar mais dados com targets válidos
- [ ] Incluir séries temporais
- [ ] Validação externa independente
- [ ] Monitoramento de drift

### Considerações Técnicas
- Retreinar modelo periodicamente
- Implementar intervalos de confiança
- Validar em subgrupos populacionais
- Integrar expertise epidemiológica

## Autor
**Amanda Monteiro do Amaral**  
Matrícula: 4052025000136  
Data: 28/09/2025

## Licença
Este projeto é para fins educacionais. Dados originais sob licença Johns Hopkins CSSE.

---
**Aviso**: Este modelo é experimental e não deve ser usado para decisões médicas sem validação adicional e supervisão de especialistas em saúde pública.
