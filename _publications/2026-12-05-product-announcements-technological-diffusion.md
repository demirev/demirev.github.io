---
title: "New Means to Old Ends: Technology Diffusion in Product Markets"
collection: publications
category: manuscripts
permalink: /publication/2026-12-05-product-announcements-technological-diffusion
excerpt: 'A novel database of hundreds of thousands of product launch announcements from 2011 to 2026, identified among several million press releases based on a custom text classifier. Products are mapped into a "need space" of user needs that each product meets. The data describe waves of technology adoption across 56 technologies; AI accounts for a quarter of all product releases in 2026.'
date: 2026-12-05
venue: 'Work in Progress'
slidesurl: 'https://demirev.github.io/files/slides-product-announcements-2026.pdf'
codeurl: 'https://github.com/demirev/product-data'
dataurl: 'https://analyzeproducts.com'
citation: 'Demirev, G. (2026). &quot;New Means to Old Ends: Technology Diffusion in Product Markets.&quot; Work in progress.'
---

**Work in progress: data and preliminary results.**

This project collects several million press releases from online aggregators and uses a text classifier trained on hand-labeled data to identify several hundred thousand product announcements among them. Each release is linked to a sender, about a third of which are linked to external data sources (e.g. Wikidata, SEC EDGAR, GLEIF) for data enrichment (stock price, founding age, revenue, etc.). A large language model pipeline standardizes each product announcement in a set of pre-defined fields: product description (what it is), target audience, and what need/problem it claims to address (what it does). The need statements are embedded and clustered at various granularities to organize the products into labeled categories. The database is available for browsing and download at [analyzeproducts.com](https://analyzeproducts.com).

Keyword matching across 56 emerging technologies reveals waves of technology adoption in product innovation, most of them small and short-lived. AI is the largest wave by a large margin, with 25% of all products being branded as "AI products" as of the end of 2026. I introduce two embedding-based measures to separate two distinct types of product innovation: **isolation** captures whether new products are far away from existing ones in need space, i.e. whether they solve previously unaddressed problems (horizontal innovation), while **differentiation** measures whether a product is distinct from its neighbours in need space with respect to *how* it tackles the problem (akin to vertical innovation). New technologies are more strongly associated with high differentiation (i.e. vertical innovation) than with high isolation (horizontal) and are more often carried by younger companies and newcomers. The expansion of need space, i.e. the introduction of high-isolation products, on the other hand, is more strongly associated with R&D intensity and lower competitive pressure.
