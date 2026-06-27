[Huggingface Models Scraper](https://apify.com/gio21/huggingface-models-scraper?fpr=data)

Search and list models on [Hugging Face](https://huggingface.co/models) by task, library, or query. Returns model id, author, downloads, likes, pipeline tag, library name, tags, dates.

## Use cases

- Discover trending models for a task (e.g. text-classification, image-segmentation).
- Build a dataset of models in a library (transformers, diffusers, sentence-transformers).
- Track model popularity over time.
- Power leaderboards or model-comparison apps.

## Input

- `search` — free-text query
- `pipelineTag` — HF task filter
- `library` — library filter
- `sort` — downloads / likes / lastModified / trending
- `maxItems` — number of models to return

## Output

Each item: `{ id, author, downloads, likes, pipeline_tag, library_name, tags, createdAt, lastModified, private, gated, url, scrapedAt }`

## Pricing

Pay per model returned: **$0.003 / model**. No charge for empty results.

## How it works

Calls the public Hugging Face Hub API (`/api/models`) with cursor pagination. No login required, no anti-bot.