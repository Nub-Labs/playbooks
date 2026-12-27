# Nub Labs Playbooks

The notebooks behind the engineering playbooks on [nublabs.com/playbooks](https://nublabs.com/playbooks). Each one evaluates a method on unseen data against a baseline, and writes the figures published on the website to `results/<name>.json`.

## Notebooks

| Playbook | Data | Runs in Colab |
|---|---|---|
| [Dependency impact, npm](foundations/pagerank/npm_pagerank.ipynb) | The npm lockfile of a reference web application | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/foundations/pagerank/npm_pagerank.ipynb) |
| [Dependency impact, PHP](foundations/pagerank/composer_pagerank.ipynb) | The Composer lockfile of Bagisto 2.4.7 | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/foundations/pagerank/composer_pagerank.ipynb) |
| [Market basket](foundations/market-basket/market_basket.ipynb) | UCI Online Retail, and a constructed teaching set | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/foundations/market-basket/market_basket.ipynb) |
| [Customer segmentation](foundations/customer-segmentation/customer_segmentation.ipynb) | UCI Online Retail, and a constructed teaching set | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/foundations/customer-segmentation/customer_segmentation.ipynb) |
| [AI customer support](ecommerce/ai-customer-support/ai_customer_support.ipynb) | TechHeaven knowledge base, 54 written questions | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/ecommerce/ai-customer-support/ai_customer_support.ipynb) |
| [Recommendation engine](ecommerce/recommendation-engine/recommendation_engine.ipynb) | UCI Online Retail, TechHeaven orders | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/ecommerce/recommendation-engine/recommendation_engine.ipynb) |
| [Semantic product search](ecommerce/semantic-product-search/semantic_product_search.ipynb) | TechHeaven catalogue, 50 judged queries | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/ecommerce/semantic-product-search/semantic_product_search.ipynb) |
| [Inventory forecasting](ecommerce/inventory-forecasting/inventory_forecasting.ipynb) | UCI Online Retail II, TechHeaven orders | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/ecommerce/inventory-forecasting/inventory_forecasting.ipynb) |
| [Review sentiment](ecommerce/review-sentiment/review_sentiment.ipynb) | UCI Sentiment Labelled Sentences, TechHeaven reviews | [Open](https://colab.research.google.com/github/Nub-Labs/playbooks/blob/main/ecommerce/review-sentiment/review_sentiment.ipynb) |
| [Procurement assistant](manufacturing/ai-procurement-assistant/ai_procurement_assistant.ipynb) | ForgeFlow | On request, see below |
| [Production planning](manufacturing/production-planning-assistant/production_planning_assistant.ipynb) | ForgeFlow, and a stated simulation | On request |
| [Supplier dashboard](manufacturing/supplier-intelligence-dashboard/supplier_intelligence_dashboard.ipynb) | ForgeFlow | On request |
| [Workflow agent](manufacturing/production-workflow-agent/production_workflow_agent.ipynb) | ForgeFlow, simulated snapshots | On request |

The manufacturing notebooks read from the ForgeFlow repository, which is available on request. With a local copy, set `FORGEFLOW_DATA` to its `data` folder.

## Data

| Dataset | What it is | How it is pinned |
|---|---|---|
| [UCI Online Retail](https://doi.org/10.24432/C5BW33), [UCI Online Retail II](https://doi.org/10.24432/C5CG6D), [UCI Sentiment Labelled Sentences](https://doi.org/10.24432/C57604) | Public data, CC BY 4.0 | Checksum. Downloaded on first run |
| [TechHeaven](https://github.com/Nub-Labs/techheaven-reference-platform) | Our ecommerce reference platform: a fictional retailer on Bagisto with synthetic orders and reviews | Commit |
| ForgeFlow | Our manufacturing reference platform: a fictional manufacturer on ERPNext with synthetic records | Commit |
| `*.v1.json` beside a notebook | Teaching sets, test questions, relevance judgements and recorded model answers | Version in the file name |

Results on synthetic data verify the implementation. Where customer behaviour matters, the notebooks use public data from real customers. Search judgements and support questions were drafted with AI assistance and have not yet been reviewed by an independent person.

## Run locally

```bash
git clone https://github.com/Nub-Labs/playbooks.git
cd playbooks
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

No API key is needed. The support and workflow agent notebooks use recorded answers from Llama 3 8B by default. If [Ollama](https://ollama.com) is running locally with `llama3`, they generate new ones instead. Set `OLLAMA_URL` to use another address. `docker-compose.yml` starts Postgres with pgvector if you want to extend the notebooks. None of them requires it.

## Changing a result

1. Edit and run the notebook from start to finish. It rewrites its file in `results/`.
2. If a dataset, question or judgement changed, raise the version in the file name and in the call to `write_results`.
3. In the website repository, run `node scripts/sync-playbook-results.mjs <path to this repository>`. Page numbers come from those files and are not typed by hand.

Questions or corrections: [open an issue](https://github.com/Nub-Labs/playbooks/issues).
