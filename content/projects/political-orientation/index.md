---
title: "Digital Consumption and Political Alignment: Evidence from Mobile Data Across Two European Elections in France"
short_title: "Digital Consumption & Elections"
date: 2024-12-01
---

{{< img class="teaser-image" src="/img/political-orientation-teaser.png" alt="Political Alignment and Mobile Service Consumption" >}}

*Predicted electoral support in the 2019 and 2024 European Parliamentary elections across the Grand Paris region. Maps show (left to right) actual vote shares and model predictions using different data sources: all mobile services, social media only, and socioeconomic indicators.*

## Motivation

How do people's political beliefs relate to their digital platform consumption? While this is a crucial question for understanding contemporary democracies, **large-scale observational evidence across multiple platforms and election cycles remains scarce**.

Traditional approaches rely on surveys (small, biased samples) or social media (self-selected platforms). We take a different approach: analyzing **passive mobile network metadata** to understand how political alignment correlates with digital service usage.

## What We Did

We analyzed passive mobile network data from a major French Mobile Network Operator (MNO) covering approximately **31% of the market** across urban and suburban metropolitan France during two European Parliament elections:

- **2019 European Parliament elections**
- **2024 European Parliament elections**

The dataset captures demands for **tens of mobile services**, including:
- Social media (Facebook, TikTok, Instagram, Twitter)
- News and information platforms
- Messaging services
- Streaming services

We integrated this with socioeconomic indicators and used **Dirichlet regression** to model vote shares as a function of digital consumption patterns.

## Key Findings

**Digital consumption provides independent political signals:**

1. **Party-Specific Patterns**:
   - **Right-wing support** → Associated with higher Facebook and TikTok consumption
   - **Centrist & progressive voters** → Higher online news, Twitter, and Instagram use

2. **Complementary to Traditional Indicators**: Digital consumption provides signals that, for several parties, **match or exceed traditional socioeconomic indicators**. Combining both increases explanatory ability by **up to 28.23%**.

3. **Cross-Election Consistency**: These associations are consistent across 2019 and 2024, providing a **population-scale view** of how mobile platform use relates to political alignment.

4. **Platform Heterogeneity**: Different platforms show distinct political correlations, suggesting platform design and algorithmic curation may influence user bases.

## Impact

This work demonstrates that:
- Network data provides a novel, privacy-respecting window into social behavior
- Platform consumption patterns are surprisingly predictive of political alignment
- Understanding these relationships is essential for digital society research and policy

## Resources

**Paper**: [Digital Consumption and Political Alignment: Evidence from Mobile Data Across Two European Elections in France](https://doi.org/10.1145/3777912.3839827) — ACM Internet Measurement Conference 2026 (IMC '26), Karlsruhe, Germany

**Code & Data**: [digital-consumption-political-alignment-france](https://github.com/nds-group/digital-consumption-political-alignment-france) — NDS Group GitHub repository

**Data & Methods:**
- Passive mobile network metadata from major French MNO (~31% market share)
- Dirichlet regression with socioeconomic feature integration
- Service-level traffic analysis (10+ platforms per user)
- Scope: 2019 & 2024 European Parliamentary elections across metropolitan France

## Press Coverage

Our study on how digital platform consumption relates to voting behavior received widespread media coverage:

**Featured Coverage**
- **El País** (Spain, Nov 2026): [article](https://elpais.com/tecnologia/2026-11-18/tiktok-moviliza-y-facebook-polariza-hacia-la-extrema-derecha-asi-describen-las-redes-nuestro-voto.html)
- **Phys.org** (Nov 2026): [article](https://phys.org/news/2026-11-reveals-link-digital-consumption-political.html)
- **EurekAlert! (AAAS)** (Nov 2026): [article](https://www.eurekalert.org/multimedia/1163151)
- **Agencia SINC** (Spain, Nov 2026): [article](https://www.agenciasinc.es/Noticias/el-tipo-de-contenido-y-redes-sociales-que-se-consumen-influye-en-el-voto)

**Additional Coverage**
- **The Objective** (Spain, Nov 2026): [article](https://theobjective.com/espana/politica/2026-11-23/contenido-redes-sociales-voto-influencia/) • **madri+d** (Spain, Nov 2026): [article](https://www.madrimasd.org/notiweb/noticias/un-nuevo-estudio-revela-creciente-relacion-entre-consumo-digital-las-preferencias-politicas) • **La Voz de Madrid** (Spain, Nov 2026): [article](https://lavozmadrid.es/en/madrid-capital/madrid/digital-consumption-increasingly-correlates-with-political-vote-study-reveals/) • **Escudo Digital** (Spain, Nov 2026): [article](https://www.escudodigital.com/tecnologia/dime-que-aplicaciones-utilizas-y-te-dire-como-votas.html) • **La Ecuación Digital** (Spain, Nov 2026): [article](https://www.laecuaciondigital.com/tecnologias/analitica-de-datos/imdea-trafico-movil-modelos-voto-municipal/) • **Zona Movilidad** (Spain, Nov 2026): [article](https://www.zonamovilidad.es/uso-aplicaciones-mejora-modelos-voto-francia-refuerza-relacion-consumo-digital) • **Mundiario** (Spain, Nov 2026): [article](https://www.mundiario.com/tecnologia-ciencia/que-red-social-utilizan-votantes-extrema-derecha-cual-moviliza-mas-electores/20261118121127453555.html) • **Más Información** (Mexico, Nov 2026): [article](https://massinformacion.com.mx/las-redes-sociales-nuevas-protagonistas-electorales/)
