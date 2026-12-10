# Dollar Exchange Rate Widget

Notebook Jupyter que busca a cotação do dólar (USD-BRL) na [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) e mostra e mostra informações em formato de widget.

## Requisitos

- Python 3.12+

## Instalação

```bash
git clone <url-do-repositorio>
cd dollar-exchange-rate-widget
python -m venv .venv
```

Ative o ambiente:

- **Windows:** `.\.venv\Scripts\Activate.ps1`
- **Linux/macOS:** `source .venv/bin/activate`

Instale as bibliotecas:

```bash
pip install jupyterlab requests pandas matplotlib ipywidgets python-dotenv tzdata
```

**Opcional:** para ter um limite maior de requisições, crie um arquivo `.env` com a sua chave da API:

```
AWESOME_API_KEY=sua_chave_aqui
```

## Execução

```bash
jupyter lab
```

Abra `widget_dolar.ipynb` e execute todas as células.

No VS Code, selecione o kernel `.venv` antes de rodar.

## Erro comum

**`ModuleNotFoundError`:** o notebook está usando outro Python. Selecione o kernel `.venv`.
