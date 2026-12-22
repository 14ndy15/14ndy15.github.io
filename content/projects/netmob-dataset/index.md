---
title: "NetMob23 Dataset: High-Resolution Multi-Region Service-Level Mobile Data Traffic Cartography"
short_title: "NetMob Dataset"
date: 2023-05-01
---

## Motivation

Understanding mobile network behavior at fine-grained spatial and service-level granularity across multiple regions is essential for network research, demand prediction, and optimization. Yet **comprehensive, production-grade datasets providing service-level traffic visibility at fine spatial resolution are exceptionally rare**.

Most available datasets are limited to:
- Aggregate (non-service-level) traffic
- Single regions or operators only
- Coarse spatial resolution (city or region level)
- Limited temporal or service-level granularity

This gap has restricted research on spatial traffic characterization, urban dynamics analysis, and service-aware network optimization.

## Dataset Overview

**NetMob23** provides unprecedented visibility into mobile network traffic across French metropolitan areas with:

- **Geographic scope**: 20 metropolitan areas across France (urban, suburban, and peripheral zones)
- **Service-level breakdown**: Traffic from 68 distinct mobile services (social media, messaging, streaming, browsing, etc.)
- **Spatial granularity**: 100×100 meter tiles enabling fine-grained urban-level analysis
- **Temporal coverage**: 77 consecutive days in 2019, capturing seasonal and weekly patterns
- **Production data**: Real network traffic from a major European Mobile Network Operator
- **Reproducibility**: Open dataset enabling reproducible research and benchmarking

### Key Characteristics

**Geographic & Spatial:**
- 20 French metropolitan areas with diverse characteristics
- 100×100 m spatial resolution for urban-scale analysis
- Covers urban centers, suburban areas, and peripheral zones

**Service Coverage:**
- 68 mobile services across all major categories:
  - Social media & messaging (Facebook, WhatsApp, Telegram, Twitter, Instagram, TikTok, Snapchat, etc.)
  - Video streaming (YouTube, Netflix, etc.)
  - Web browsing and search
  - News and information
  - Cloud services
  - And 50+ additional services

**Temporal Characteristics:**
- 77 consecutive days of observation (2019)
- <!-- TODO(owner): Confirm temporal resolution (minutes/5-minutes/15-minutes) -->
- Complete coverage capturing daily and weekly patterns

## Research Applications

The NetMob23 dataset enables research on:

1. **Traffic Characterization**: Understanding how different services contribute to regional traffic
2. **Demand Prediction**: Building models to forecast service-level demand
3. **Network Optimization**: Service-aware resource allocation and routing
4. **Quality of Experience**: Studying service performance patterns
5. **Energy Efficiency**: Optimizing network operation based on service demands
6. **User Behavior Analysis**: Understanding regional and temporal service consumption patterns

## Dataset Access & Community

**NetMob2023 Challenge:**
- Annual data science challenge leveraging the dataset
- Competitive platform for network traffic research
- Open to academic researchers and industry practitioners
- Focus on real-world network problems and optimization

## Resources

- **Dataset & Challenge**: [NetMob2023 Challenge Platform](https://netmob2023challenge.networks.imdea.org/)
- **Code & Data**: [netmob2023challenge](https://github.com/nds-group/netmob2023challenge) — NDS Group GitHub repository
- **Paper**: [The NetMob23 Dataset: A High-resolution Multi-region Service-level Mobile Data Traffic Cartography](https://doi.org/10.48550/arXiv.2305.06933) — arXiv Preprint 2305.06933
- **Presentation**: IMDEA Networks Annual International Workshop 2023, Madrid, May 2023
- **Authors**: Orlando E. Martínez-Durive, Sambit Mishra, Cezary Ziemlicki, Stefania Rubrichi, Zbigniew Smoreda, Marco Fiore

## Impact & Community Adoption

The NetMob23 dataset has become a **reference benchmark** for:
- Network traffic research in Europe
- Machine learning on mobile network data
- Academic publications on mobile network characterization
- Industry collaborations on network optimization problems
