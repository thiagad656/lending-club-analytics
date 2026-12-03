# Lending Club Analytics - Presentation Videos

Documentação centralizada de todas as apresentações em vídeo do projeto Lending Club Analytics (Happen Bank).
*Centralized documentation for all video presentations of the Lending Club Analytics (Happen Bank) project.*

---

# Português

## Visão Geral

Este documento centraliza as apresentações em vídeo referentes à análise diagnóstica da carteira de crédito do Lending Club (Happen Bank), detalhando a metodologia de correção monetária (CPI em Dólares Constantes de 2018), engenharia de atributos e planos de ação para resgate do custo de oportunidade.

## Apresentações Disponíveis

### Lending Club Presentation (PT-BR)

- **Título:** Lending Club Presentation (PT-BR)
- **Apresentador:** Thiago da Silva
- **Duração:** 12 min 46 seg
- **Plataforma:** YouTube
- **Link Direto:** [Assistir no YouTube](https://www.youtube.com/watch?v=U1-fgg8Igsg)

#### Resumo da Apresentação

1. **Visão Geral & Métricas da Carteira:**
   - **Volume:** US$ 20,3 bilhões financiados distribuídos em 1,34 milhão de contratos encerrados (2007–2018).
   - **Performance:** Lucro líquido acumulado de US$ 3,33 bilhões, com Retorno Sobre Ativo (ROA) histórico de **4,43% a.a.**
   - **Contexto Econômico:** 11 anos de amostragem cobrindo ciclos de crise (Subprime 2007–2008) e expansão de crédito nos EUA.
   - **Meta & Custo de Oportunidade:** Meta de ROA definida em **4,00% a.a.** (baseada em benchmarks como Discover e Synchrony), identificando **US$ 299,5 milhões** em custo de oportunidade oculto (contratos com ROA < 4,00%).

2. **Engenharia de Atributos & Segmentação:**
   - **Faixas de Renda (`classe_renda`):** Quintis estatísticos de A a E calculados diretamente sobre a amostragem da carteira.
   - **Comprometimento Orçamentário (`faixa_comprometimento`):** Leve (≤ 10% da renda), Moderado (10%–20%) e Severo/Sufocado (> 20%).
   - **Distribuição de Risco:** Quase 2/3 do portfólio alocados no nível Leve, compensando o risco dos níveis mais expostos.

3. **Diagnóstico & Teses Mapeadas:**
   - **Tese 1 (Custo no "Miolo"):** O nível Sufocado representa apenas 1% dos empréstimos (US$ 27,6M em custo de oportunidade). O nível Moderado (10%–20% DTI) concentra quase **80% do custo de oportunidade** (~US$ 239 milhões) e 27% das vendas de crédito.
   - **Análise por Nota de Crédito:** As notas **C, D e E** representam 78% do custo de oportunidade do miolo (US$ 185 milhões). A nota C sozinha possui mais de 105 mil contratos com ROA de 3,58% (gerando ~US$ 42M de custo de oportunidade devido à escala). As notas A e B possuem retorno excepcional (4,6%), enquanto F e G têm baixa escala e retorno abaixo de 50% da meta (US$ 48M de custo de oportunidade).
   - **Tese 2 (Prazo vs. Renda):** Empréstimos de 60 meses em faixas de renda inferiores (D e E) geram perdas de US$ 85,6 milhões por inadimplência acumulada não compensada pela taxa de juros, ao contrário das faixas superiores (+US$ 128 milhões).
   - **Anomalia da Nota G:** Contratos de 36 meses na nota G geram prejuízo (juros não cobrem calotes iniciais), enquanto contratos de 60 meses sustentam retorno positivo via alta taxa de juros.

4. **Planos de Ação Recomendados:**
   - **Ação 1:** Bloquear opção de 60 meses nas classes de renda inferiores (D e E), redirecionando para 36 meses (recuperando até US$ 85,6M em perdas).
   - **Ação 2:** Reprecificação de juros no miolo (+45 a +80 bps) nas notas C, D e E (resgate direto de até US$ 123,75M).
   - **Ação 3:** Eliminar prazo de 36 meses na nota G (revertendo US$ 1M de prejuízo em US$ 4M de lucro).
   - **Visão Conservadora & Impacto Final:** Devido à sobreposição das ações 1 e 2 nos mesmos contratos, considera-se a recuperação direta de **US$ 123,75 milhões** na Fase 1, restando US$ 175,75 milhões para a Fase 2, elevando o ROA anualizado da carteira de **4,43% para 4,57% a.a.**.

#### Marcadores de Tempo (Timestamps)

- `00:00:00` - Introdução e Visão Geral da Carteira (2007–2018)
- `00:01:16` - Modelo de Negócio do Lending Club e Papel do Investidor
- `00:02:27` - Métrica de ROA e Definição da Meta de 4,00% a.a.
- `00:03:52` - Engenharia de Atributos: Renda Real e Comprometimento Orçamentário
- `00:05:15` - Tese 1: Custo de Oportunidade no "Miolo" (Comprometimento Moderado)
- `00:06:14` - Detalhamento das Notas de Crédito (C, D, E vs. A, B vs. F, G)
- `00:08:10` - Tese 2: Desempenho por Prazo de Contrato (36 vs. 60 meses) e Classe de Renda
- `00:10:05` - Análise do Caso Atípico da Nota de Crédito G
- `00:10:35` - Recomendações Estratégicas e Visão Conservadora de Impacto
- `00:11:56` - Elevação do ROA Final (4,43% para 4,57% a.a.) e Encerramento

### Lending Club Presentation (EN-US)

- **Título:** Lending Club Presentation (EN-US)
- **Apresentador:** Thiago da Silva
- **Duração:** 5 min 23 seg
- **Plataforma:** YouTube (legendas em inglês)
- **Link Direto:** [Assistir no YouTube](https://www.youtube.com/watch?v=u18NKglshbk)

#### Resumo da Apresentação

Versão executiva condensada do pitch, em inglês: mesmo diagnóstico, mesmas teses e mesmas recomendações da versão PT-BR (ver resumo acima), em menos da metade do tempo.

#### Marcadores de Tempo (Timestamps)

- `00:00:00` - Visão Geral da Carteira e Correção Monetária (CPI)
- `00:00:40` - Modelo de Negócio e Dinâmica do Investidor
- `00:01:05` - Métrica de ROA e Meta de 4,00% a.a.
- `00:01:33` - Segmentação: Classe de Renda e Comprometimento Orçamentário
- `00:02:01` - Tese 1: Custo de Oportunidade no "Miolo"
- `00:02:25` - Detalhamento por Nota de Crédito
- `00:02:49` - Matriz Integrada
- `00:03:06` - Tese 2: Prazo do Contrato vs. Classe de Renda
- `00:03:35` - Impacto Financeiro por Classe de Renda
- `00:03:51` - O Paradoxo da Nota G
- `00:04:05` - Recomendações Estratégicas
- `00:04:47` - Conclusão e Elevação do ROA

---

# English

## Overview

This document centralizes the video presentations for the Lending Club (Happen Bank) credit portfolio diagnostic analysis, detailing the monetary adjustment methodology (2018 Constant Dollars CPI), feature engineering, and strategic action plans for opportunity cost recovery.

## Available Presentations

### Lending Club Presentation (PT-BR)

- **Title:** Lending Club Presentation (PT-BR)
- **Presenter:** Thiago da Silva
- **Duration:** 12 min 46 sec
- **Platform:** YouTube
- **Direct Link:** [Watch on YouTube](https://www.youtube.com/watch?v=U1-fgg8Igsg)

#### Executive Summary

1. **Portfolio Overview & Key Metrics:**
   - **Volume:** $20.3 billion funded across 1.34 million closed contracts (2007–2018).
   - **Performance:** $3.33 billion accumulated net profit, with a historical Return on Assets (ROA) of **4.43% p.a.**
   - **Economic Context:** 11-year sample covering the 2007–2008 Subprime crisis through U.S. credit expansion.
   - **Target & Opportunity Cost:** Internal ROA target set at **4.00% p.a.** (benchmarked against Discover and Synchrony), revealing **$299.5 million** in hidden opportunity cost (loans with ROA < 4.00%).

2. **Feature Engineering & Segmentation:**
   - **Income Brackets (`classe_renda`):** Statistical quintiles A through E calibrated on the underlying portfolio distribution.
   - **Budget Commitment (`faixa_comprometimento`):** Light (≤ 10% of income), Moderate (10%–20%), and Severe (> 20%).
   - **Risk Distribution:** Nearly two-thirds of portfolio volume allocated to the Light commitment tier, offsetting risk in higher-exposure tiers.

3. **Diagnostics & Key Hypotheses:**
   - **Hypothesis 1 (Cost in the "Middle"):** The Severe tier represents only 1% of loans ($27.6M opportunity cost). The Moderate tier (10%–20% DTI) holds nearly **80% of total opportunity cost** (~$239 million) and 27% of loan volume.
   - **Credit Grade Analysis:** Grades **C, D, and E** represent 78% of opportunity cost in the middle segment ($185 million). Grade C alone has over 105k contracts with a 3.58% ROA (generating ~$42M in opportunity cost due to scale). Grades A and B show exceptional returns (4.6%), while F and G lack scale and yield < 50% of target ($48M opportunity cost).
   - **Hypothesis 2 (Term vs. Income):** 60-month loans in lower income classes (D and E) cause $85.6 million in losses due to uncompensated cumulative default risk, unlike upper income classes (+$128 million).
   - **Grade G Anomaly:** 36-month contracts in Grade G incur net losses (interest rate fails to cover early defaults), whereas 60-month terms remain profitable due to high interest rate compensation.

4. **Recommended Action Plans:**
   - **Action 1:** Block 60-month terms in lower income classes (D and E), redirecting to 36 months (recovering up to $85.6M in losses).
   - **Action 2:** Target interest rate repricing (+45 to +80 bps) in middle segment grades C, D, and E (direct recovery up to $123.75M).
   - **Action 3:** Eliminate 36-month option for Grade G loans (reversing $1M loss into $4M profit).
   - **Conservative View & Final Impact:** Accounting for overlap between Actions 1 and 2, Phase 1 directly recovers **$123.75 million**, leaving $175.75 million for Phase 2, lifting annualized portfolio ROA from **4.43% to 4.57% p.a.**.

#### Timestamps

- `00:00:00` - Introduction and Portfolio Overview (2007–2018)
- `00:01:16` - Business Model & Investor Value Proposition
- `00:02:27` - Return on Assets (ROA) Metric & 4.00% p.a. Target Setup
- `00:03:52` - Feature Engineering: Real Income & Budget Commitment
- `00:05:15` - Hypothesis 1: Opportunity Cost in the "Middle" Segment (Moderate DTI)
- `00:06:14` - Credit Grade Deep-Dive (C, D, E vs. A, B vs. F, G)
- `00:08:10` - Hypothesis 2: Term Length Analysis (36 vs. 60 Months) by Income Class
- `00:10:05` - Grade G Portfolio Anomaly Analysis
- `00:10:35` - Strategic Recommendations & Conservative Impact View
- `00:11:56` - Final Portfolio ROA Uplift (4.43% to 4.57% p.a.) & Conclusion

### Lending Club Presentation (EN-US)

- **Title:** Lending Club Presentation (EN-US)
- **Presenter:** Thiago da Silva
- **Duration:** 5 min 23 sec
- **Platform:** YouTube (English subtitles)
- **Direct Link:** [Watch on YouTube](https://www.youtube.com/watch?v=u18NKglshbk)

#### Executive Summary

Condensed English version of the executive pitch: same diagnostics, hypotheses and recommendations as the PT-BR presentation (see summary above), in less than half the time.

#### Timestamps

- `00:00:00` - Portfolio Overview and Inflation Adjustment (CPI)
- `00:00:40` - Business Model and Investor Dynamics
- `00:01:05` - ROA Metric and the 4.00% Hurdle
- `00:01:33` - Segmentation: Income Class and Payment Burden
- `00:02:01` - Thesis 1: Opportunity Cost in "The Middle"
- `00:02:25` - Breakdown by Credit Grade
- `00:02:49` - Integrated Matrix
- `00:03:06` - Thesis 2: Loan Term vs. Income Class
- `00:03:35` - Financial Impact by Income Class
- `00:03:51` - The Grade G Paradox
- `00:04:05` - Strategic Recommendations
- `00:04:47` - Conclusion and ROA Uplift
