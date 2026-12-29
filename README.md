<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-naver"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Naver Scraper for Python. Search, news and blog posts." width="100%">
  </picture></a>
</p>

# Naver Scraper for Python

Choose `scrape_web_search` or `scrape_image_search` for a query. Use `scrape_news_article` or `scrape_blog_post` to read specific URLs.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-naver) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/naver-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [naver.py](naver.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_blog_post` | `urls` | None |
| `scrape_image_search` | `query` | `max_pages`, `sort`, `period`, `scrape_all_pages` |
| `scrape_news_article` | `urls` | None |
| `scrape_web_search` | `query` | `max_pages`, `sort`, `period`, `scrape_all_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_web_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/naver-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
