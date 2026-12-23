# Minimal replacement for the algolia/docsearch-scraper image, which Algolia
# removed from Docker Hub. Built from the scraper's source (build context is a
# checkout of github.com/algolia/docsearch-scraper at a pinned commit).
#
# Chrome/Selenium are not installed: they are only needed when the config uses
# js_render or named regex groups in start_urls, which config/docsearch-config.json
# does not.
FROM python:3.6-slim

WORKDIR /root

ENV LC_ALL=C.UTF-8 \
    LANG=C.UTF-8 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Install the exact dependency versions pinned in the scraper's Pipfile.lock
COPY Pipfile.lock .
RUN python -c "import json; d = json.load(open('Pipfile.lock'))['default']; print('\n'.join(k + v['version'] for k, v in d.items() if 'version' in v))" > requirements.txt \
    && pip install -r requirements.txt

COPY scraper/src ./src

ENTRYPOINT ["python", "-m", "src.index"]
