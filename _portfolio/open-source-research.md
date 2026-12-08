---
title: "Open Source and Research"
excerpt: "chatLib, LLMAPI Gateway, and applied research on multi-turn Text-to-SQL"
collection: portfolio
permalink: /portfolio/open-source-research/
group: project
order: 3
---

**Resource search and applied research · 开源贡献与研究成果**

### chatLib | RAG and LLM book search | Team development

Contributed to a natural-language book-search application. React, Flask and Spring Boot connect the interface to Chroma and LangChain for semantic retrieval, metadata filtering and MMR reranking.

<figure style="display: block;">
  <a href="{{ '/images/portfolio/chatlib/chatlib-search.png' | relative_url }}">
    <img src="{{ '/images/portfolio/chatlib/chatlib-search.png' | relative_url }}" alt="chatLib natural-language book search interface">
  </a>
  <figcaption>Natural-language book search with semantic retrieval and metadata filtering.</figcaption>
</figure>

[github.com/mcxiaoxiao/chatLib](https://github.com/mcxiaoxiao/chatLib)

**Relevant experience.** Building a searchable resource library, connecting frontend features to APIs and databases, and documenting setup.

### Other open-source work

[github.com/mcxiaoxiao](https://github.com/mcxiaoxiao) · 1,000+ Stars

- **Data:** [xiaohongshuCrawler](https://github.com/mcxiaoxiao/xiaohongshuCrawler) · [bookdata-visual](https://github.com/mcxiaoxiao/bookdata-visual)
- **Cybersecurity:** [AttackAgentDetect](https://github.com/mcxiaoxiao/AttackAgentDetect) · [CyberDefense-LLM](https://github.com/mcxiaoxiao/CyberDefense-LLM) · [wangan.online](https://wangan.online)
- **AI research:** [annotated-transformer-Chinese](https://github.com/mcxiaoxiao/annotated-transformer-Chinese) · [AutoGen-DI](https://github.com/mcxiaoxiao/AutoGen-DI)

### LLMAPI Gateway

Model adapters, asynchronous tasks, and stored outputs with status tracking. The project covers API integration and reliable application services. [Project notes]({{ '/posts/llmapi-gateway' | relative_url }})

### Selected Publications | 代表性论文

**[QDA-SQL: Questions Enhanced Dialogue Augmentation for Multi-Turn Text-to-SQL]({{ '/publication/QDA-SQL' | relative_url }})**<br>
*CICAI 2026 · Second author*<br>
Led dialogue generation, validation and evaluation. The method generated 10,874 dialogues with 65,393 turns. [Paper](https://arxiv.org/pdf/2406.10593) · [Poster]({{ '/files/QDA-SQL_CICAI2026_Poster_DogComic.pdf' | relative_url }})

**[Evaluating and Enhancing LLMs for Multi-turn Text-to-SQL with Multiple Question Types]({{ '/publication/MMSQL' | relative_url }})**<br>
*IJCNN 2025 · First author*<br>
Built the MMSQL benchmark and evaluated a multi-agent framework. Llama3-70B SQL execution accuracy rose from 66.4% to 74.8% with the framework. [IEEE paper](https://ieeexplore.ieee.org/document/11228279) · [arXiv](https://arxiv.org/abs/2412.17867)

**[AdaCOS: adaptive differential privacy shuffle model based on cosine similarity]({{ '/publication/AdaCOS' | relative_url }})**<br>
*Journal of King Saud University Computer and Information Sciences 38, article 54 (2026) · Fourth author*<br>
Contributed core algorithm ideas for adaptive privacy protection based on cosine similarity in federated learning. [Journal article](https://link.springer.com/article/10.1007/s44443-025-00397-5)
