# projeto-5

Descrição
- Projeto para análise exploratória e modelagem de dados para prever renovação de contrato (`condition`) a partir de atributos em `dados.xlsx`. Notebooks: [notebook.ipynb](notebook.ipynb), [teste.ipynb](teste.ipynb).

Estrutura do repositório
- [notebook.ipynb](notebook.ipynb) — notebook principal com EDA e modelagem.
- [teste.ipynb](teste.ipynb) — notebook auxiliar.
- [pyproject.toml](pyproject.toml) — metadados e dependências.
- `dados.xlsx` — arquivo de dados (não incluso).

Requisitos
- Python >= 3.12
- Dependências principais:
  - openpyxl >= 3.1.5
  - scikit-learn >= 1.8.0
  - seaborn >= 0.13.2
  - pandas, matplotlib

Instalação rápida (PowerShell)
```powershell
python -m venv .venv
[Activate.ps1](http://_vscodecontentref_/2)
pip install openpyxl>=3.1.5 scikit-learn>=1.8.0 seaborn>=0.13.2 pandas matplotlib

Dados
- Coloque dados.xlsx na raiz do projeto. O notebook carrega com pandas.read_excel(..., engine="openpyxl").
- Colunas esperadas (conforme o notebook): sexo, idade, media_atraso, condition.

Atributos (conforme o notebook)
- sexo: 1 = feminino; 0 = masculino
- media_atraso: média de dias de atraso no pagamento das faturas no ano
- condition: 0 = não renovou o contrato; 1 = renovou o contrato

Fluxo de trabalho
- Abra notebook.ipynb no Jupyter ou VS Code.
- Execute as células de EDA (visualizações, cruzamentos e heatmap de correlação).
- Prepare features: X = df.drop("condition", axis=1) e y = df["condition"].
- Divida os dados com train_test_split e treine modelos com scikit-learn.
- Avalie com acurácia, precisão, recall, F1; use validação cruzada e ajuste de hiperparâmetros.

Objetivo de avaliação
- Avaliar modelos com métricas padrão e iterar para melhorar desempenho.

Observações
- Atualize a descrição em pyproject.toml conforme necessário.
- Inclua licença e contato do autor se desejar.
'@ | Out-File -Encoding UTF8 README.md