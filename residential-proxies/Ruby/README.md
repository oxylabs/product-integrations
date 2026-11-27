# Residential Proxies Ruby Example

This example demonstrates how to use [residential proxy API](https://developers.oxylabs.io/residential-proxies/index.html?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877#quick-start)

## Global variables

Set up the script using the following constants (see settings.rb)

* Username (String) - Username of a proxy user
* Password (String) - Password of a proxy user
* Timeout (Integer) - Seconds to wait for a connection and data retrieval until timing out
* RequestsRate (Integer) - Number of requests to make per one second
* RetriesNum (Integer) - Number of times to retry if initial request was unsuccessful
* UrlListName (String) - Filename of a txt file with the URLs that needs to scraped
* ProxyAddress (String) - Residential proxies endpoint

## Prerequisites

The following tools need to be present on your system
* ruby >= 3.0.3

## How to run the script

Install dependencies
```
bundle install
```

Execute the script:
```
ruby main.rb
```
