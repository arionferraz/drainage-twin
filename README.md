# DrainageTwin

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB.svg)](https://www.python.org/)
[![PostgreSQL + PostGIS](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS-336791.svg)](https://postgis.net/)

Sistema *software-first* de monitoramento e previsão hiperlocal contra **alagamentos** e **inundações urbanas** em **Porto Alegre (RS)**, construído sobre dados públicos abertos e arquitetura reproduzível.

> [!WARNING]
> **Aviso de Responsabilidade:** O DrainageTwin é um projeto **experimental e informativo**. Ele **não substitui** os alertas, orientações ou protocolos oficiais da Defesa Civil, do DMAE ou de órgãos meteorológicos competentes.

---

## Visão Geral

Em ambientes urbanos como Porto Alegre, eventos hídricos críticos resultam de dois fenômenos distintos que exigem tratamento separado na modelagem:

* **Inundação:** elevação gradual ou rápida do nível do Lago Guaíba e seus tributários pressionando o sistema de proteção contra cheias (diques e pôlderes).
* **Alagamento:** precipitação local intensa que excede a capacidade de escoamento da micro e macrodrenagem urbana.

O DrainageTwin adota uma abordagem **software-first** (sem depender de hardware proprietário no MVP), integrando séries hidrológicas, meteorológicas e dados espaciais abertos para gerar previsões antecipadas por unidade hidráulica.

```mermaid
flowchart LR
    A["Fontes Abertas\n(ANA, Defesa Civil RS,\nINMET, Open-Meteo, MDT)"] --> B["PostgreSQL + PostGIS\n(raw -> staging -> features)"]
    B --> C["Modelo Encadeado\n1D Temporal -> 2D Espacial\n(Baselines, LSTM, SHAP)"]
    C --> D["Validacao & Saidas\n(Backtest 2 modos,\nAnalitica, API/Alertas)"]
```

---

## Etapa Atual (`v1` — Início da Fase 1)

Após o congelamento do protótipo inicial (`v0`, desenvolvido no contexto dos desafios *iTwin4Good* e *AI4Good*), o repositório iniciou a construção iterativa da **versão 1 (`v1`)**.

* **Recorte geográfico inicial (MVP):** **Pôlderes 12 a 16** (faixa central/orla de Porto Alegre — Menino Deus, Praia de Belas, Azenha, Av. Ipiranga e Cidade Baixa). A região combina regime híbrido (chuva urbana + remanso do Guaíba/Dilúvio), maior proximidade de estações de monitoramento e histórico consistente de ocorrências para validação.
* **Estado atual:** governança inicial e estruturação pública do repositório concluídas.
* **Próximo passo imediato:** subir a fundação de dados local (PostgreSQL em camadas `raw`, `staging` e `features`) e implementar os coletores idempotentes das fontes públicas abertas.

---

## Roadmap Técnico (`v1`)

- [ ] **Fase 1 — Fundação de Dados, SQL e ETL** *(em andamento)*
  - Modelagem relacional em camadas (`raw`, `staging`, `features`) em PostgreSQL.
  - Coleta automatizada e idempotente de fontes abertas (ANA, INMET, Open-Meteo).
  - Cadastro de metadados hidráulicos do recorte Pôlderes 12–16 e Análise Exploratória de Dados (EDA).
- [ ] **Fase 2 — Baselines e Modelagem Temporal**
  - Validação estritamente temporal (`TimeSeriesSplit`) sem *data leakage*.
  - Baselines tabulares (`scikit-learn`) comparados a modelos sequenciais (LSTM).
  - Calibração de limiares de alerta orientada ao custo de falsos negativos em eventos raros.
- [ ] **Fase 3 — Operação Contínua e Monitoramento**
  - Versionamento de experimentos e modelos.
  - Serviço de inferência automatizada (API + worker) e rotina de comparação previsto × observado.
  - Monitoramento de falhas de coleta e detecção de *data/model drift*.
- [ ] **Fase 4 — Expansão e Explicabilidade**
  - Ampliação gradual para outras regiões hidráulicas de Porto Alegre (como Zona Norte e bacias sem dique).
  - Camada de explicabilidade (XAI) para transparência dos fatores que disparam cada alerta.

---

## Modelo Open-Core e Licença

Este repositório contém o **núcleo aberto** do projeto (coleta de dados públicos, ETL, modelagem e documentação técnica), licenciado sob a **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**.

Configurações operacionais de ambiente, segredos e extensões específicas de produção são mantidas separadamente em infraestrutura privada.

---

## Histórico (`v0`) & Documentação

* **Decisões de Arquitetura:** [Índice de ADRs](docs/adr/README.md)
* **Registro de Mudanças:** [CHANGELOG](CHANGELOG.md)
* **Protótipo original (`v0`):** Branch [`v0-Legacy`](https://github.com/arionferraz/drainage-twin/tree/v0-Legacy) · Release [`v0.1.0-legacy`](https://github.com/arionferraz/drainage-twin/releases/tag/v0.1.0-legacy)
