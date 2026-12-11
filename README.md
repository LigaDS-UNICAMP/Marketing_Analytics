# 📊 Marketing Analytics — Análise de Redes Sociais da Liga

## 📌 Visão Geral do Projeto
O **Marketing Analytics** é um projeto voltado à coleta automatizada, tratamento e análise estratégica de dados das redes sociais da **Liga de Data Science da Unicamp (`@ligadsunicamp`)**[cite: 17, 23, 32]. O objetivo central é superar as limitações das métricas nativas das plataformas, extraindo dados diretamente via APIs REST para gerar insumos orientados a dados que apoiem o planejamento de conteúdo e engajamento do time de marketing[cite: 17, 32].

---

## 🎯 Objetivos e Escopo
* **Integração com APIs REST:** Configurar fluxos de autenticação OAuth 2.0 e consumir endpoints oficiais da **Instagram Graph API** e da **LinkedIn API**[cite: 19, 22, 32, 33].
* **Extração de Métricas e Insights:** Coletar metadados da conta e métricas individuais de desempenho das publicações (alcance, visualizações, curtidas, comentários, salvamentos, compartilhamentos, visitas ao perfil e tempo de retenção em vídeos/Reels)[cite: 24, 33].
* **Engenharia de Recursos e Tratamento:** Padronizar registros históricos, ajustar fusos horários (`UTC` para `America/Sao_Paulo`) e calcular KPIs como **Taxa de Engajamento por Alcance (ERR)**, taxa de conversão em visitas ao perfil e qualidade de interação[cite: 29, 30, 32, 33].
* **Análise Exploratória e Visualização:** Identificar padrões sazonais, os melhores dias e horários para publicação e os formatos de mídia de maior performance (`IMAGE`, `VIDEO`/`REELS` e `CAROUSEL_ALBUM`)[cite: 26, 27, 28, 29, 30, 33].

---

## 🔍 Principais Descobertas e Limitações Técnicas
* **Limitação da API do LinkedIn:** Durante a integração via endpoint `/v2/userinfo`, verificou-se que o acesso gratuito retorna apenas dados do perfil pessoal autenticado, exigindo aprovação em programas pagos/parceiros para leitura de métricas de páginas organizacionais (*Company Pages*)[cite: 20]. Por isso, o pipeline analítico concentrou-se nos dados completos extraídos do Instagram[cite: 23, 24, 26].
* **Panorama Geral (Instagram):** Foram consolidadas **190.257 visualizações totais**, **63.999 contas alcançadas** e **6.057 curtidas**, com picos expressivos de alcance registrados em maio/2024 e outubro/2025[cite: 26].
* **Melhores Horários e Dias:** **Quinta-feira** (especialmente às 14h), **Domingo** (pico às 18h) e **Sábado** (picos às 16h e 22h) destacaram-se como os dias de maior alcance médio[cite: 27].
* **Performance por Formato de Mídia:**
  * **Vídeos / Reels:** Lideram a média de interações totais por publicação (especialmente às quintas-feiras) e apresentam a maior taxa de compartilhamento (*Share Rate*)[cite: 28, 30].
  * **Imagens Estáticas:** Apresentam a maior taxa média de conversão de alcance para visitas ao perfil (> 2%) e a maior taxa de comentários por curtida (*Comment Rate*)[cite: 29, 30].

---

## ⚙️ Tecnologias Utilizadas
* **Linguagem:** Python 3.10+[cite: 32, 33]
* **Integração Web / APIs:** `requests`, `json` (Instagram Graph API v17.0 / v20.0 / v24.0 e LinkedIn API v2)[cite: 20, 23, 33]
* **Manipulação e Análise de Dados:** `pandas`, `numpy`[cite: 32, 33]
* **Visualização de Dados:** `matplotlib`, `seaborn`[cite: 33]
* **Ambiente de Desenvolvimento:** Jupyter Notebook / Google Colab[cite: 33]

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/marketing-analytics.git](https://github.com/seu-usuario/marketing-analytics.git)
   cd marketing-analytics
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # No Linux/macOS:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as credenciais de API:**
   Crie um arquivo `.env` na raiz do projeto (não versionado) com os tokens obtidos no portal **Meta for Developers** e **LinkedIn Developers**:
   ```env
   IG_USER_ID=seu_instagram_business_id
   META_APP_ID=seu_app_id
   META_APP_SECRET=sua_chave_secreta
   META_ACCESS_TOKEN=seu_token_de_longa_duracao
   ```

5. **Execute os Notebooks:**
   Abra o notebook principal no Jupyter Notebook, VS Code ou Google Colab para executar o pipeline de extração (`dados_mkt.csv`) e visualizar os gráficos de insights[cite: 33].

---

## 👥 Equipe Responsável
* **João Fernando de Barros Gamba** *(Responsável pelo Projeto)*[cite: 16, 32]
* **Adriano Kenzo Osako Camargo**[cite: 16]
* **Arthur Luiz Lopes Araujo**[cite: 16]
* **Beatriz Heimy Shirosaki Yanagihara**[cite: 16]
* **Enzo Outa Paiva**[cite: 16]
* **Maria Eduarda de Souza Gomes**[cite: 16]
