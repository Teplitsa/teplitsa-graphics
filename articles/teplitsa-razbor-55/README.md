# teplitsa-razbor-55

[← Все графики](../../README.md)

SVG — для сайта, PNG — для соцсетей и мессенджеров. Ссылки «скачать» сразу скачивают файл.

## Два CDN GitHub потеряли почти 1/5 соединений

Попытки TCP-соединения (SYN) к адресам в каждой из четырех сетей CDN GitHub с домашнего ШПД в Санкт-Петербурге, 14–15 декабря 2026 года (UTC)

![Два CDN GitHub потеряли почти 1/5 соединений](teplitsa-github-cdn-syn-loss-ru-article.png)

Скачать: [SVG](teplitsa-github-cdn-syn-loss-ru-article.svg?raw=1) · [PNG](teplitsa-github-cdn-syn-loss-ru-article.png?raw=1) · [данные (CSV)](teplitsa-github-cdn-syn-loss-ru-article.csv?raw=1)

- Источник: замеры авторов; замеры авторов, 19 ежечасных прогонов
- Данные на 2026-12-15
- Оговорка: Сети CDN: 185.199.108.0/24–185.199.111.0/24. Период: 14.12, 22:30 — 15.12, 16:30 UTC. С российских дата-центров и эталонов в ЕС к тем же адресам потерь нет; с этого подключения нет потерь и к github.com и его API.
- Имя файла: `teplitsa-github-cdn-syn-loss-ru-article`

## В Новосибирске соединения с PyPI ждали в среднем 15 секунд

Проверки доступа к PyPI по точкам замеров, 13–15 декабря 2026 года (UTC)

![В Новосибирске соединения с PyPI ждали в среднем 15 секунд](teplitsa-pypi-vantage-points-ru-article.png)

Скачать: [SVG](teplitsa-pypi-vantage-points-ru-article.svg?raw=1) · [PNG](teplitsa-pypi-vantage-points-ru-article.png?raw=1) · [данные (CSV)](teplitsa-pypi-vantage-points-ru-article.csv?raw=1)

- Источник: замеры авторов; замеры авторов, ежечасные проверки
- Данные на 2026-12-15
- Оговорка: Ответы на TCP — доля попыток соединения, на которые ответили четыре IP-адреса PyPI в CDN Fastly. Pip-подобный клиент перебирает адреса по очереди и ждет на каждом до 15 с, как сам pip. Среднее — медиана. Период: 13.12, 22:30 — 15.12, 16:30 UTC.
- Имя файла: `teplitsa-pypi-vantage-points-ru-article`

