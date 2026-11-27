# Residential Proxies PHP Example

This example demonstrates how to use [residential proxy API](https://developers.oxylabs.io/residential-proxies/index.html?utm_source=github&utm_medium=referral&utm_content=product-integrations&groupid=877#quick-start) 

## Global variables

Set up the script using the following constants

* USERNAME (String) - Username of a proxy user
* PASSWORD (String) - Password of a proxy user
* TIMEOUT (Integer) - Seconds to wait for a connection and data retrieval until timing out
* PROXY_ADDRESS (String) - Residential proxies endpoint.
* REQUESTS_RATE (Integer) - Number of requests to make per one second
* RETRIES_NUM (Integer) - Number of times to retry if initial request was unsuccessful
* URL_LIST_NAME (String) - Filename of a txt file with the URLs that needs to scraped

## Prerequisites

The following tools need to be present on your system
* composer >= 2
* php >= 8.0

## How to run the script

Install dependencies using composer:
```
$ composer install
```

Execute the main file:
```
$ php main.php
```
