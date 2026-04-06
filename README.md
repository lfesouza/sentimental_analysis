# 🚀 Social Listening Pipeline: Análise de Sentimentos com n8n, Gemini AI & Supabase

![Status](https://img.shields.io/badge/Status-Concluído-success)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/AI-Google_Gemini-4285F4?logo=google&logoColor=white)
![Supabase](https://img.shields.io/badge/Database-Supabase_PostgreSQL-3ECF8E?logo=supabase&logoColor=white)

## 📌 Sobre o Projeto
Este projeto consiste em uma arquitetura completa de Engenharia de Dados e Inteligência Artificial para **Social Listening**. O objetivo é extrair comentários de postagens do Instagram, tratar os dados, aplicar análise de sentimentos utilizando um LLM (Large Language Model) e armazenar as informações em um banco de dados relacional normalizado para posterior consumo em painéis de Business Intelligence.

A orquestração de ponta a ponta foi construída utilizando o **n8n**, garantindo que o fluxo rode de forma autônoma e com tratamento de erros integrado.

## 🛠️ Stack Tecnológica
* **Orquestração e ETL:** n8n
* **Extração de Dados (Web Scraping):** Apify (Instagram Comments Scraper)
* **Inteligência Artificial (LLM):** Google Gemini (PaLM API) via LangChain
* **Armazenamento de Dados:** PostgreSQL (Supabase)
* **Notificação:** Gmail API
* **Visualização de Dados:** Power BI *(Em desenvolvimento)*

## ⚙️ Arquitetura do Pipeline de Dados

O fluxo de dados segue o padrão **ELT (Extract, Load, Transform) / ETL** automatizado:

1. **Trigger Semanal:** Um gatilho temporal (`Schedule Trigger`) inicia o fluxo automaticamente toda segunda-feira.
2. **Extração (Data Ingestion):** O nó da Apify acessa as URLs alvo no Instagram e raspa os comentários mais recentes, retornando um payload em JSON.
3. **Data Quality & Cleansing:** Os dados passam por um loop e um filtro lógico (`If Node`). Expressões JavaScript (`$json.text.trim()`) são utilizadas para garantir que comentários vazios ou contendo apenas espaços em branco sejam descartados, economizando requisições da API de IA.
4. **Análise de Sentimentos (AI Processing):** Comentários válidos são enviados ao modelo do **Google Gemini**, que os categoriza em `Positive`, `Neutral` ou `Negative`.
5. **Carga Relacional (Data Storage):** Os dados processados são divididos e inseridos no banco de dados Supabase respeitando a modelagem relacional estruturada.
6. **Alerta de Conclusão:** O nó do Gmail envia um e-mail confirmando o sucesso da operação.

## 🗄️ Modelagem do Banco de Dados

O banco de dados PostgreSQL foi desenhado seguindo as melhores práticas de modelagem relacional (Star Schema base) para otimizar as futuras consultas analíticas (DAX) no Power BI. 

Foi estabelecida **Integridade Referencial** entre as tabelas:

* **Tabela Dimensão (`posts`):**
  * `id_post` (Primary Key, Unique Constraint)
  * `url`
* **Tabela Fato (`comentarios`):**
  * `id_comentario` (Primary Key)
  * `id_post` (Foreign Key -> referenciando `posts(id_post)` com deleção em *Cascade*)
  * `sentimento_classificacao` (Text)
  * `texto` (Text)
  * `autor` (Varchar)
  * `curtidas` (Integer)
  * `data_comentario` (Timestamp)

*(O fluxo lida com a inserção de `posts` via estratégia de "Continue On Fail" para lidar com a duplicação natural de chaves estrangeiras advindas do scraper de comentários).*

## 🚀 Como importar e testar este projeto

Se você deseja rodar este pipeline no seu próprio ambiente n8n:

1. Clone este repositório.
2. No seu n8n, vá até a aba de **Workflows**, clique nos três pontos no canto superior direito e selecione **Import from File**.
3. Selecione o arquivo `Ai Agent com Apify.json` presente neste repositório.
4. **Configuração de Credenciais:** O arquivo JSON foi higienizado por questões de segurança. Você precisará reconectar ou criar suas próprias credenciais para os seguintes nós:
   * **Apify API**
   * **Google Gemini API**
   * **Supabase (PostgreSQL)**
   * **Gmail OAuth2**
5. Configure suas tabelas no Supabase com o schema detalhado acima e execute o fluxo!

## 📊 Próximos Passos
O pipeline de dados já está populando o Data Warehouse (Supabase). A próxima etapa do projeto é conectar o **Power BI** diretamente ao banco PostgreSQL para desenvolver um Dashboard interativo com métricas de sentimento ao longo do tempo, ranking de usuários mais engajados e nuvem de palavras.

---
*Desenvolvido por **Luis Felipe de Souza** - Analista de Dados & Estudante de Ciência de Dados*
