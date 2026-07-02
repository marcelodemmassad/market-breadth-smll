# 📊 Market Breadth — Small Caps (SMLL)

App Streamlit com Market Breadth do índice Small Cap (SMLL) da B3: % de ativos acima da MM20, MM50 e MM200, gráfico do benchmark (SMAL11) e painel de Avanços vs Declínios.

A lista de tickers foi montada a partir da carteira do ETF **SMAL11** (iShares BM&FBOVESPA Small Cap), que replica o índice SMLL — a B3 não disponibiliza um ticker do índice puro no Yahoo Finance, então o SMAL11 é usado como benchmark no gráfico de preço.

---

## 🚀 Como publicar no Streamlit Cloud (grátis)

### 1. Criar conta no GitHub
Acesse [github.com](https://github.com) e crie uma conta gratuita se ainda não tiver.

### 2. Criar um repositório novo
- Clique em **New repository**
- Nome sugerido: `market-breadth-smll`
- Deixe como **Public**
- Clique em **Create repository**

### 3. Fazer upload dos arquivos
No repositório criado, clique em **uploading an existing file** e suba os dois arquivos:
- `app.py`
- `requirements.txt`

### 4. Publicar no Streamlit Cloud
- Acesse [share.streamlit.io](https://share.streamlit.io)
- Faça login com sua conta do GitHub
- Clique em **New app**
- Selecione seu repositório `market-breadth-smll`
- Branch: `main`
- Main file path: `app.py`
- Clique em **Deploy!**

Pronto! Em 2-3 minutos seu app estará no ar com uma URL do tipo:
`https://seuusuario-market-breadth-smll-app-xxxxxx.streamlit.app`

---

## ✏️ Personalizar

No arquivo `app.py`, na seção **Configurações** da sidebar, você pode alterar:
- **Data inicial** diretamente pelo seletor de data no app
- **Tickers** na lista `TICKERS` no código (composição do SMLL via carteira do SMAL11)

⚠️ A carteira do SMLL é revisada periodicamente pela B3 (geralmente quadrimestral/trimestral). Vale revisar a lista `TICKERS` de tempos em tempos contra a carteira mais recente do SMAL11 (disponível no site da BlackRock) para manter o indicador fiel à composição atual do índice.

---

## 🔄 Atualizar dados

Os dados são buscados do Yahoo Finance toda vez que você abre ou recarrega a página.
Também há um botão **Recarregar dados** na sidebar para forçar atualização.
