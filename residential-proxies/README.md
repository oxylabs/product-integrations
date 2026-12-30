<p align="center">
    <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=product-integrations&utm_campaign=banner&groupid=877">
      <img src="../images/oxy_logo.png" alt="Oxylabs logo" width="218">
    </a>
</p>

<h2 align="center">
  Oxylabs Residential Proxies
</h2>

<p align="center">
Oxylabs offers 100M+ Residential Proxies from all around the world. They can be filtered by country, city or ASN.
  
</p>

## Navigation Key

- [Features](#features)
- [How Residential Proxies work](#how-residential-proxies-work)
- [Getting started](#getting-started)
- [Integrations](#integrations)
- [Contacts](#contacts)

## Features

- Unlimited concurrent sessions
- IP whitelisting 
- Sticky session support
- Lookalike sessions (a lost exit node is replaced by a matching IP)
- Public API
- Global coverage (state & city)
- Multiple country selection (up to 20 countries per request)
- Fast speed and uptime 
 
### Lookalike sessions

If the exit node goes offline, a lookalike session continues on an IP with the same city, ISP and device platform instead of an unrelated one. Use `sessid_similar_ip` in place of `sessid` in the proxy username:

```text
customer-USERNAME-cc-US-city-los_angeles-sessid_similar_ip-abc123-sesstime-30:PASSWORD
```
 
### Multiple country selection

A single request can target up to 20 countries instead of one. List the ISO 3166-1 alpha-2 codes, comma-separated, in the `cc` parameter of the proxy username:

```text
customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD
```

IPs are distributed in proportion to the pool available in each country. Other location parameters (city, state, ASN, coordinates) do not apply alongside a country list. See the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877).

## How Residential Proxies work

Our residential IPs originate from internet service providers (ISPs) all around the world. To better understand how they work, check out our video on Residential Proxies:

[![](https://img.youtube.com/vi/uN8Y3MZpj8U/0.jpg)](https://www.youtube.com/watch?v=uN8Y3MZpj8U)
  
## Getting started
<br> 1. [Create an Oxylabs account](https://dashboard.oxylabs.io/registration?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877)
<br> 2. Choose Residential Proxies as the desired product
<br> 3. Get contacted by our team and set up your proxies or purchase using self-service portal
<br> 4. Start scraping

For a detailed guide on how to implement and start using Residential Proxies, check out our [quick start guide](https://oxylabs.io/blog/residential-proxies-quick-start-guide?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877). 

Oxylabs Residential Proxies also have a self-service (Fast Checkout) feature for two of our residential proxy plans – Starter and Business. These options become available after [registering an account](https://dashboard.oxylabs.io/registration?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877). 

For a detailed breakdown on how to use our self-service, be sure to check out this [step-by-step guide](https://oxylabs.io/blog/fast-checkout-guide?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877).

And if you’d like to see a visual demonstration, check out the video below.

[![](https://img.youtube.com/vi/fdLA_gP6sHw/0.jpg)](https://www.youtube.com/watch?v=fdLA_gP6sHw)

## Integrations

- [C#](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/CSharp)
- [GoLang](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/GoLang)
- [Java](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/Java)
- [Node.js](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/Nodejs)
- [PHP](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/PHP)
- [Python](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/Python)
- [Ruby](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/Ruby)
- [Shell](https://github.com/oxylabs/product-integrations/tree/master/residential-proxies/Shell)



## Contacts
Email - hello@oxylabs.io
<br><a href="https://oxylabs.drift.click/oxybot">Live chat</a>
