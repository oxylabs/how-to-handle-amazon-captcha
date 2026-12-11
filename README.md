# How to Handle Amazon CAPTCHA When Scraping

[![Oxylabs promo code](https://github.com/oxylabs/how-to-handle-amazon-captcha/blob/main/15-How-to-Handle-Amazon-CAPTCHA-When-Scraping.png)](https://oxylabs.io/products/web-api/scrape/ecommerce/amazon?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Take a look at the process of handling CAPTCHAs when collecting public data from Amazon with the [Amazon Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/amazon?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877) endpoint in [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877). You can find the full guide on our [blog](https://oxylabs.io/blog/bypass-amazon-captcha?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877).

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

- [Why Amazon shows a CAPTCHA](#why-amazon-shows-a-captcha)
- [Setting up a simple scraper](#setting-up-a-simple-scraper)
- [Using Amazon Scraper API](#using-amazon-scraper-api)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Final word](#final-word)
- [Contacts](#contacts)

## Why Amazon shows a CAPTCHA

Amazon serves a CAPTCHA page — usually the "Enter the characters you see below" screen — when a
request looks automated rather than human. The usual triggers are:

- **Request rate.** Many requests from one IP address in a short window.
- **Datacenter IPs.** Address ranges known to belong to hosting providers rather than homes.
- **Thin fingerprints.** A request with no browser headers, no cookies and no TLS fingerprint that
  matches a real browser.
- **Repetition.** The same header set and request pattern over and over.

The CAPTCHA is returned with HTTP 200, so a scraper that only checks the status code will happily
save the block page as if it were a product page. Check the body for a CAPTCHA form before parsing.

Two ways to handle it are shown below: a plain script that runs into the CAPTCHA, and the Oxylabs
API, which rotates residential IPs, renders the page and retries so the CAPTCHA does not appear.

## Setting up a simple scraper

This scraper will likely encounter a CAPTCHA.

```python
import requests

custom_headers = {
    "Accept-language": "en-GB,en;q=0.9",
    "Accept-Encoding": "gzip, deflate, br",
    "Cache-Control": "max-age=0",
    "Connection": "keep-alive",
    "User-agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.1 Safari/605.1.15",
}

url = "https://www.amazon.com/SAMSUNG-Border-Less-Compatible-Adjustable-LS24AG302NNXZA/dp/B096N2MV3H?ref_=Oct_DLandingS_D_fe3953dd_2"

response = requests.get(url, headers=custom_headers)

with open('with_captcha.html', 'w') as file:
    file.write(response.text)
```

## Using Amazon Scraper API

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877) instead.

The API is designed to avoid CAPTCHAs.

```python
import requests
from pprint import pprint


payload = {
    'source': 'amazon',
    'url': 'https://www.amazon.com/dp/B096N2MV3H',
    'parse': True
}

response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('username', 'password'),
    json=payload,
)


pprint(response.json())

with open('without_captcha.json', 'w') as file:
    file.write(response.text)
```

## Practical use cases

| Use case | Why the CAPTCHA matters |
| --- | --- |
| Price monitoring | A CAPTCHA page parsed as a product page silently writes empty or wrong prices |
| Catalogue and ASIN collection | Blocked requests leave holes in the catalogue you are building |
| Review and rating tracking | Reviews load behind the same anti-bot layer as the listing |
| Competitor research at scale | Volume is exactly what triggers the block, so it needs handling by design |
| Scheduled data pipelines | An unattended nightly job needs retries to be automatic, not manual |

## Why choose Oxylabs?

- **CAPTCHAs handled for you:** residential IPs, browser-grade fingerprints and JavaScript rendering, so the block page does not appear.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Reliable success rates:** built to keep working as the target site's markup and anti-bot defenses change.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Why does Amazon show "Enter the characters you see below"?

Amazon decided the request looked automated. Request rate, a datacenter IP, missing browser headers
and a repeating request pattern are the common reasons.

### Can I solve the Amazon CAPTCHA automatically?

Solving it is the wrong goal. The better approach is not triggering it: residential IPs, real
browser fingerprints, sensible request pacing and retries. The Oxylabs API does this for you.

### Does changing the User-Agent fix it?

Rarely on its own. A realistic User-Agent helps, but the IP address, TLS fingerprint and request
rate matter more. The simple script above sends full browser headers and is still blocked.

### How do I detect a CAPTCHA page in code?

Check the response body, not just the status code — a CAPTCHA page returns HTTP 200. Look for the
CAPTCHA form or the phrase in the markup, and retry the request instead of parsing it.

### Will slowing my scraper down be enough?

It helps, but a single IP making predictable requests is still identifiable, and slowing down caps
how much data you can collect. Rotating residential IPs removes both problems.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877) — all parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877)

## Final word

Follow our technical [documentation](https://developers.oxylabs.io/api-targets/e-commerce/amazon?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877) for all available API parameters.

In case of any issues, please contact us at support@oxylabs.io

Looking to scrape more other Amazon data? [Amazon Scraper](https://github.com/oxylabs/amazon-scraper), [Amazon ASIN Scraper](https://github.com/oxylabs/amazon-asin-scraper), [How to Scrape Amazon Prices](https://github.com/oxylabs/how-to-scrape-amazon-prices), [Scraping Amazon Product Data](https://github.com/oxylabs/how-to-scrape-amazon-product-data)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-handle-amazon-captcha&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
