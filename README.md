# Previsão de Vendas Rossmann

Previsão de faturamento das próximas seis semanas para cada loja da rede Rossmann, entregue como **API de inferência** e consultável por um **bot no Telegram**.

O projeto cobre o ciclo completo: dado bruto, análise exploratória, seleção de atributos, comparação de modelos, ajuste de hiperparâmetros e publicação — em vez de parar no notebook.

---

## Problema de negócio

O CFO da rede precisa definir o orçamento de reforma das lojas. Para isso, quer saber quanto cada loja vai faturar nas próximas seis semanas. Hoje a estimativa é feita loja a loja, de forma manual e inconsistente.

A solução precisa chegar até quem decide, sem exigir que ele abra um notebook. Daí o bot: o gerente manda o número da loja no Telegram e recebe a previsão.

---

## Resultado

Modelo final, **XGBoost Regressor** após ajuste de hiperparâmetros:

| Métrica | Valor |
|---|---|
| MAE | 719,14 |
| MAPE | 10,60% |
| RMSE | 1.043,37 |

Na validação cruzada, comparando algoritmos antes do ajuste:

| Modelo | MAE CV | MAPE CV | RMSE CV |
|---|---|---|---|
| **XGBoost Regressor** | 1057,93 ± 145,68 | 0,15 ± 0,02 | 1513,43 ± 206,00 |
| Decision Tree | 1137,12 ± 298,31 | 0,16 ± 0,03 | 1734,64 ± 494,82 |
| LGBM | 1449,10 ± 183,35 | 0,20 ± 0,01 | 2080,82 ± 249,66 |
| Linear Regression | 2081,73 ± 295,63 | 0,30 ± 0,02 | 2952,52 ± 468,37 |

O desempenho linear bem abaixo dos modelos de árvore indica que o fenômeno não é linear, o que justificou seguir com XGBoost.

A previsão também é entregue com **cenário pessimista e otimista** por loja, derivados do erro médio absoluto — a faixa importa mais que o número isolado para quem vai comprometer orçamento.

---

## Arquitetura

```mermaid
flowchart LR
    A[Telegram<br/>gerente envia numero da loja] --> B[Bot Flask<br/>rossmann-bot.py]
    B --> C[API de previsao<br/>webapp/handler.py]
    C --> D[Pipeline Rossmann<br/>limpeza, features, encoding]
    D --> E[(Modelo XGBoost<br/>model_rossmann.pkl)]
    E --> C
    C --> B
    B --> A
```

O bot não carrega modelo. Ele lê o CSV da loja, chama a API por HTTP e devolve a resposta formatada no chat — as duas peças escalam e são publicadas de forma independente.

---

## Estrutura

```
notebooks/               ciclos de CRISP-DM, do m02 ao m10
webapp/                  API de previsao (deploy)
  handler.py             endpoint /rossmann/predict
  rossmann/Rossmann.py   pipeline de limpeza, features e predicao
  model/                 modelo serializado
  parameter/             scalers e encoders ajustados no treino
rossmann-telegram-api/   bot do Telegram
data/                    dados brutos
model/                   saida do notebook m10
parameter/               saida dos notebooks m05 a m09
```

As pastas `model/` e `parameter/` na raiz são **destino de escrita dos notebooks**: os `pickle.dump` do treino gravam ali. Os artefatos que a API carrega ficam versionados dentro de `webapp/`, para que o deploy não dependa de rodar notebook.

---

## Como rodar

### API de previsão

```bash
cd webapp
pip install -r requirements.txt
python handler.py
```

Sobe em `http://localhost:5000`. O endpoint aceita `POST` em `/rossmann/predict` com os registros da loja em JSON.

A instância publicada responde no mesmo formato:

```bash
curl -X POST https://rossmann-model-gqbf.onrender.com/rossmann/predict \
  -H 'Content-Type: application/json' \
  -d '{}'
```

### Bot do Telegram

O bot **exige** a variável de ambiente `TELEGRAM_TOKEN`, obtida com o [@BotFather](https://t.me/botfather). O token nunca deve ser escrito no código: este repositório é público.

```bash
cd rossmann-telegram-api
pip install -r requirements.txt
export TELEGRAM_TOKEN='seu_token_aqui'
python rossmann-bot.py
```

No Windows, em PowerShell, use `$env:TELEGRAM_TOKEN='seu_token_aqui'`.

Por padrão o bot chama a API hospedada. Para apontar para uma instância local:

```bash
export PREDICT_URL='http://localhost:5000/rossmann/predict'
```

### Notebooks

```bash
pip install -r requirements.txt
```

---

## Tecnologias

Python · Pandas · NumPy · Scikit-learn · XGBoost · LightGBM · Boruta · Flask · Telegram Bot API

---

## Observações

- Os dados são do [desafio Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales) do Kaggle. Nenhum número aqui representa operação real de empresa.
- O projeto nasceu do curso **Data Science em Produção**, da Comunidade DS.
- A API está publicada no Render, em plano gratuito. A instância hiberna após um período sem uso, então **a primeira chamada pode levar cerca de um minuto** para responder enquanto o serviço sobe. As seguintes são imediatas.
