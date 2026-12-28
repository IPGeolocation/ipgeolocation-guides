# IPGeolocation.io JavaScript Client-Side Plugin

## Overview
This document explains how to set up and use the IPGeolocation.io JavaScript Client-Side Plugin. It includes detailed descriptions of configuration options, example usage, and error handling. The plugin lets you use two APIs: the [IP Geolocation API](https://ipgeolocation.io/documentation/ip-location-api.html) and the [IP Security API](https://ipgeolocation.io/documentation/ip-security-api.html), so you can add geolocation and IP threat detection features to your website or app.

This plugin provides accurate geolocation details for any IPv4 or IPv6 address. It provides important information such as country, state, city, postal code, latitude, longitude, accuracy radius, confidence level, DMA code, connection type, ISP/company information, and ASN data. These details help you show location-based content or understand where your users are coming from. You can also get abuse contact information, which helps you report suspicious or malicious activity.

Along with location data, the plugin also includes security lookup capability if you have a paid plan subscription. It can detect VPNs, proxy usage, residential proxies, Tor connections, relay networks, anonymous activity, known attackers, bots, spam sources, and cloud hosting providers, and also provides a threat score to assess risk.

The plugin further offers extra features like time zone details, currency information, and device data parsed from the User-Agent string. These details help you customize content, set the correct time zone, or display prices in the user's local currency.

## Client-Side Plugin Purpose

With our **free plan**, you get basic location details like country, state, city, postal code, currency, basic ASN, and time zone. Paid plans include the same features and add the `network` object (connection type, route, anycast and CDN flags), full ASN details (type, domain, allocation date, RIR), the `company` object, user-agent parsing, hostname resolution, security threat detection, abuse contact data, geo accuracy fields, and DMA codes.

The plugin runs in your visitors' browsers, so keep your API key out of the page. On a paid plan, register your site as a Request Origin and create the plugin without `apiKey`. On the free plan, have the page call a route on your own server, which adds the key and calls the API.

> [!IMPORTANT]
> For a side-by-side comparison of features in each plan, please see the table on our [Pricing page](https://ipgeolocation.io/pricing.html).

This plugin lets developers integrate and use IP geolocation data in their web projects. Developers can use this plugin for various purposes, such as:

1. **Geographic Redirection:** Redirect visitors to region-specific site versions to enhance user experience and compliance with local regulations.
2. **Analytics Enhancement:** Use geolocation data to analyze web traffic and user behavior, enhancing site and content strategies.
3. **Marketing Geo-targeting & Region Segmentation:** Personalize content, offers, or marketing campaigns based on the visitor's region, DMA code, or currency for higher engagement and conversion.
4. **Form Automation:** Pre-fill forms with country, state, city, postal code, and currency information, speeding up the checkout and registration processes.
5. **Digital Rights Management:** Restrict or grant access to content based on the user's location to comply with legal restrictions.
6. **ISP & ASN Attribution:** Determine the internet service provider and ASN ownership behind an IP address for auditing, routing analysis, and attribution.
7. **Suspicious Traffic Detection & Filtering:** Detect and mitigate malicious activities by identifying traffic from suspicious locations or those using VPNs, proxies, Tor, relays, and known attackers.
8. **Abuse Contact Identification:** Identify abusive or malicious IPs by retrieving their registered abuse contacts, enabling automated reporting and proactive threat response.
9. **Access Control:** Block or restrict access from specific countries to comply with export controls or to reduce fraud and abuse.
10. **Hostname Resolution (DB, Live, Fallback):** Retrieve the hostname of an IP using a fast internal database, live DNS lookup, or a fallback of both. Useful for reverse DNS auditing and attribution.
11. **Client Environment Profiling:** Gain insights into the client's device, browser, and operating system to support adaptive UI/UX and environment-specific optimizations.
12. **Timezone Synchronization:** Display times and dates in the local time zone for events, posts, or deadlines, ensuring clarity and consistency for global users.
13. **Language and Currency Customization:** Automatically display content in the user's language and currency based on their geographic location.

> [!TIP]
> Our JavaScript plugin lets you easily integrate location and security intelligence directly into your website or web application. It enables you to deliver dynamic, personalized, and secure user experiences by providing real-time features such as geolocation details, security threat detection, and more, without requiring complex backend setup.

## Table of Contents
1. [Requirements](#requirements)
2. [How to Get Your API Key](#how-to-get-your-api-key)
3. [Configurations](#configurations)
   - [IPGeolocationAPI: Authentication & Input](#ipgeolocationapi-authentication--input)
   - [IPGeolocationAPI: Basic Response Customization](#ipgeolocationapi-basic-response-customization)
   - [IPGeolocationAPI: include Options and Plan Availability](#ipgeolocationapi-include-options-and-plan-availability)
   - [IPGeolocationAPI: Storage Option](#ipgeolocationapi-storage-option)
   - [IPSecurityAPI: Authentication & Input](#ipsecurityapi-authentication--input)
   - [IPSecurityAPI: Response Customization](#ipsecurityapi-response-customization)
   - [IPSecurityAPI: Storage Option](#ipsecurityapi-storage-option)
   - [Network Access and Browser Storage](#network-access-and-browser-storage)
4. [Setup Plugin](#setup-plugin)
5. [API Key Usage Example](#api-key-usage-example)
   - [No API Key](#no-api-key-registered-request-origin)
   - [Your Own Server Route (Every Plan)](#your-own-server-route-every-plan)
6. [Free Plan Examples](#free-plan-examples)
   - [Get Default Geolocation Fields](#get-default-geolocation-fields)
   - [Filtering Specific Fields from the Response](#filtering-specific-fields-from-the-response)
7. [Paid Plan Examples](#paid-plan-examples)
   - [Geolocation with Default Fields](#geolocation-with-default-fields)
   - [Retrieving Geolocation Data in Multiple Languages](#retrieving-geolocation-data-in-multiple-languages)
   - [Include Hostname and User-Agent](#include-hostname-and-user-agent)
   - [Include Geo Accuracy Fields](#include-geo-accuracy-fields)
   - [Include DMA Code](#include-dma-code)
   - [Include Abuse Contact Information](#include-abuse-contact-information)
   - [Include Security Information](#include-security-information)
   - [Include All Optional Modules](#include-all-optional-modules)
8. [IPSecurityAPI Examples](#ipsecurityapi-examples)
   - [Basic Security Lookup](#basic-security-lookup)
   - [Return Only Specific Security Fields](#return-only-specific-security-fields)
   - [Exclude Specific Security Fields](#exclude-specific-security-fields)
9. [Error Handling](#error-handling)

---

## Requirements
- Active internet connection
- **An IPGeolocation.io account**: Sign up at [IPGeolocation.io](https://ipgeolocation.io)
- **Paid plan**: your site registered as a Request Origin, so the page needs no API key
- **Free plan**: a route on your own server that holds the API key

## How to Get Your API Key

1. **Sign up** here: [https://app.ipgeolocation.io/signup](https://app.ipgeolocation.io/signup)
2. If you signed up with an email address, verify it with the link we email you. Google and GitHub sign-ups skip this step.
3. **Log in** to your account: [https://app.ipgeolocation.io/login](https://app.ipgeolocation.io/login)
4. After logging in, navigate to your **Dashboard** to find your API key: [https://app.ipgeolocation.io/dashboard](https://app.ipgeolocation.io/dashboard)

Use the API key only on your server. For the plugin, add your site as a Request Origin in the same dashboard (paid plans).

---

## Configurations

By default, the plugin waits up to 2 minutes for an API response and accepts responses up to 16 MiB. If you need a different limit, set `timeoutMs` (milliseconds) or `maxResponseBytes` (bytes) when you create the client. The plugin stops at redirects.

### IPGeolocationAPI: Authentication & Input
| Option      | Type   | Description                                                                                  |
|-------------|--------|----------------------------------------------------------------------------------------------|
| `apiKey`    | string | Leave it unset on a live page. From a registered Request Origin (available only on paid plans), the plugin needs no key. A key set here can be read by anyone who opens the page. |
| `ipAddress` | string | IPv4, IPv6, or domain name to query. If omitted, the plugin auto-detects the user's IP.      |

### IPGeolocationAPI: Basic Response Customization
| Option     | Type   | Description                                                                           |
|------------|--------|---------------------------------------------------------------------------------------|
| `fields`   | string | Comma-separated list of fields to include in the response. Available on all plans.    |
| `excludes` | string | Comma-separated list of fields to exclude from the response. Available on all plans.  |
| `lang`     | string | Language code for translated fields (default: `en`). Requires a paid plan. Supported values: `de`, `ru`, `ja`, `fr`, `cn`, `es`, `cs`, `it`, `ko`, `fa`, `pt`, `ar`. |

### IPGeolocationAPI: include Options and Plan Availability
| Option                        | Type    | Description                                                          | Free | Paid |
|-------------------------------|---------|----------------------------------------------------------------------|:----:|:----:|
| `includeHostname`             | boolean | Include hostname from IPGeolocation.io's IP-Hostname database.          |  ✖   |  ✔   |
| `includeLiveHostname`         | boolean | Use live DNS sources to resolve hostname.                            |  ✖   |  ✔   |
| `includeHostnameFallbackLive` | boolean | Try database first, fall back to live sources if not found.          |  ✖   |  ✔   |
| `includeUserAgent`            | boolean | Include parsed client browser and device info.                       |  ✖   |  ✔   |
| `includeGeoAccuracy`          | boolean | Add `accuracy_radius`, `confidence`, and `locality` to `location`.  |  ✖   |  ✔   |
| `includeDmaCode`              | boolean | Add `dma_code` to the `location` object (US IPs only).              |  ✖   |  ✔   |
| `includeAbuse`                | boolean | Include IP abuse contact information.                                |  ✖   |  ✔   |
| `includeSecurity`             | boolean | Include VPN, proxy, Tor, relay, and threat detection.                |  ✖   |  ✔   |
| `includeAll`                  | boolean | Include all optional modules in a single request (`include=*`).      |  ✖   |  ✔   |

> [!NOTE]
> No `include` options are available on the free plan. Time zone data (`time_zone` object) is included by default in the response on free and paid plans without requiring a separate include option.

> [!NOTE]
> Only one of `includeHostname`, `includeLiveHostname`, or `includeHostnameFallbackLive` should be set to `true` at a time. If multiple are passed, the API applies precedence: `liveHostname` → `hostname` → `hostnameFallbackLive`.

### IPGeolocationAPI: Storage Option
| Option                 | Type    | Description                                                                                                                                                                  |
|------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `saveToSessionStorage` | boolean | Caches successful responses for the same endpoint, request options and API key. API keys are hashed in cache identifiers. Requests continue without caching if browser storage is unavailable, or if an API key is used and Web Crypto is unavailable. |

---

### IPSecurityAPI: Authentication & Input
| Option      | Type   | Description                                                                                 |
|-------------|--------|---------------------------------------------------------------------------------------------|
| `apiKey`    | string | Leave it unset on a live page. From a registered Request Origin (available only on paid plans), the plugin needs no key. A key set here can be read by anyone who opens the page. |
| `ipAddress` | string | IPv4 or IPv6 address to query. If omitted, the plugin auto-detects the user's IP.           |

### IPSecurityAPI: Response Customization
| Option     | Type   | Description                                                                                    |
|------------|--------|------------------------------------------------------------------------------------------------|
| `fields`   | string | Comma-separated list of `security` object fields to include (e.g. `security.threat_score`).  |
| `excludes` | string | Comma-separated list of `security` object fields to exclude (e.g. `security.is_tor`).        |

### IPSecurityAPI: Storage Option
| Option                 | Type    | Description                                                                                                                                                               |
|------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `saveToSessionStorage` | boolean | Caches successful responses for the same endpoint, request options and API key. API keys are hashed in cache identifiers. Requests continue without caching if browser storage is unavailable, or if an API key is used and Web Crypto is unavailable. |

> [!NOTE]
> The `IPSecurityAPI` class calls the dedicated `/v3/security` endpoint. `getSecurity()` returns the API response. By default, it includes `ip` and `security`. It does not support geolocation, time zone, user-agent, or other fields. Each successful security lookup costs **2 API credits**. For more details about API credits and usage limits, please visit our [Credits usage page](https://ipgeolocation.io/documentation/credits-usage.html). To combine security data with geolocation in one response, use `IPGeolocationAPI` with `includeSecurity: true`.

### Network Access and Browser Storage

The plugin also sends a background GET to `https://us-central1-ipgeolocation-414906.cloudfunctions.net/task`. It sends no API key or lookup parameters in that request. After a successful response, the plugin stores a 24-hour marker named `geoLocationData` in `localStorage`. This is separate from the lookup-result cache controlled by `saveToSessionStorage`. If your site restricts outbound connections, allow this host as well.

---

## Setup Plugin
To access this service, add the following JavaScript tag (usually within the `<head>` block of your pages).

```html
<script src="https://static.ipgeolocation.io/ipgeolocation-api-plugin.v3.0.3.js"></script>
```

---

## API Key Usage Example
Shows two ways to look up a visitor without putting an API key in the page: the plugin from a registered Request Origin (available only on paid plans), and a route on your own server (every plan).

On a paid plan, register your site as a Request Origin in the dashboard before using the first example. On the free plan, use the second example: your server makes the lookup with a key stored in an environment variable.

### No API Key (Registered Request Origin)
```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI();

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```

### Your Own Server Route (Every Plan)
The page calls your server, and your server calls the API with the key. The key never reaches the browser.
```html
<script>
    (async () => {
        try {
            // /api/location is a route on your own server.
            // It adds your API key and the visitor's IP address, then calls https://api.ipgeolocation.io/v3/ipgeo.
            const response = await fetch("/api/location");
            const resp = await response.json();

            if (response.ok) {
                console.log(resp);
            } else {
                console.log("Something went wrong while fetching data", resp);
            }
        } catch (error) {
            console.log("Something went wrong while fetching data", error);
        }
    })();
</script>
```

---

## Free Plan Examples

These examples request only fields that the free plan returns. Without an API key, they run only from a registered Request Origin, which needs a paid plan.

### Get Default Geolocation Fields
```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI();

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "8.8.8.8",
  "location": {
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "country_capital": "Washington, D.C.",
    "state_prov": "California",
    "state_code": "US-CA",
    "district": "Santa Clara",
    "city": "Mountain View",
    "zipcode": "94043-1351",
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "is_eu": false,
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "geoname_id": "6301403",
    "country_emoji": "🇺🇸"
  },
  "country_metadata": {
    "calling_code": "+1",
    "tld": ".us",
    "languages": ["en-US", "es-US", "haw", "fr"]
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "symbol": "$"
  },
  "asn": {
    "as_number": "AS15169",
    "organization": "Google LLC",
    "country": "US"
  },
  "time_zone": {
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -7,
    "current_time": "2026-03-27 10:00:00.000-0700",
    "current_time_unix": 1774630800.000,
    "current_tz_abbreviation": "PDT",
    "current_tz_full_name": "Pacific Daylight Time",
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time",
    "is_dst": true,
    "dst_savings": 1,
    "dst_exists": true,
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "dst_start": {
      "utc_time": "2026-03-08 TIME 10:00",
      "duration": "+1.00H",
      "gap": true,
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "overlap": false
    },
    "dst_end": {
      "utc_time": "2026-11-01 TIME 09:00",
      "duration": "-1.00H",
      "gap": false,
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "overlap": true
    }
  }
}
```

### Filtering Specific Fields from the Response
Use `fields` and `excludes` together to get the `location` object while omitting continent fields.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location",
            excludes: "location.continent_code,location.continent_name",
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "8.8.8.8",
  "location": {
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "country_capital": "Washington, D.C.",
    "state_prov": "California",
    "state_code": "US-CA",
    "district": "Santa Clara",
    "city": "Mountain View",
    "zipcode": "94043-1351",
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "is_eu": false,
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "geoname_id": "6301403",
    "country_emoji": "🇺🇸"
  }
}
```

---

## Paid Plan Examples

### Geolocation with Default Fields
On a paid plan, the default response includes additional objects such as `network`, `asn`, `company`, and richer `asn` fields.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI();

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "8.8.8.8",
  "location": {
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "country_capital": "Washington, D.C.",
    "state_prov": "California",
    "state_code": "US-CA",
    "district": "Santa Clara",
    "city": "Mountain View",
    "zipcode": "94043-1351",
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "is_eu": false,
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "geoname_id": "6301403",
    "country_emoji": "🇺🇸"
  },
  "country_metadata": {
    "calling_code": "+1",
    "tld": ".us",
    "languages": ["en-US", "es-US", "haw", "fr"]
  },
  "network": {
    "connection_type": "",
    "route": "8.8.8.0/24",
    "is_anycast": true,
    "is_cdn": false,
    "cdn_provider_name": ""
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "symbol": "$"
  },
  "asn": {
    "as_number": "AS15169",
    "organization": "Google LLC",
    "country": "US",
    "type": "HOSTING",
    "domain": "google.com",
    "date_allocated": "2000-03-30",
    "rir": "ARIN"
  },
  "company": {
    "name": "Google LLC",
    "type": "HOSTING",
    "domain": "google.com"
  },
  "time_zone": {
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -7,
    "current_time": "2026-03-27 10:00:00.000-0700",
    "current_time_unix": 1774630800.000,
    "current_tz_abbreviation": "PDT",
    "current_tz_full_name": "Pacific Daylight Time",
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time",
    "is_dst": true,
    "dst_savings": 1,
    "dst_exists": true,
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "dst_start": {
      "utc_time": "2026-03-08 TIME 10:00",
      "duration": "+1.00H",
      "gap": true,
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "overlap": false
    },
    "dst_end": {
      "utc_time": "2026-11-01 TIME 09:00",
      "duration": "-1.00H",
      "gap": false,
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "overlap": true
    }
  }
}
```

### Retrieving Geolocation Data in Multiple Languages
Here is an example to get the geolocation data for the client's IP address in Russian (`ru`):

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            lang: "ru",
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```

> [!TIP]
> Check out all available language options here: [Response in multiple languages](https://ipgeolocation.io/documentation/ip-location-api.html#response-in-multiple-languages).

### Include Hostname and User-Agent
`includeHostname`, `includeLiveHostname`, and `includeHostnameFallbackLive` are available on paid plans. Use only one at a time.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location.country_name,location.country_capital",
            includeHostname: true,
            includeUserAgent: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "4.5.6.7",
  "hostname": "4.5.6.7",
  "location": {
    "country_name": "United States",
    "country_capital": "Washington, D.C."
  },
  "user_agent": {
    "user_agent_string": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36",
    "name": "Chrome",
    "type": "Browser",
    "version": "143.0.0.0",
    "version_major": "143",
    "device": {
      "name": "Linux Desktop",
      "type": "Desktop",
      "brand": "Unknown",
      "cpu": "Intel x86_64"
    },
    "engine": {
      "name": "Blink",
      "type": "Browser",
      "version": "143.0.0.0",
      "version_major": "143"
    },
    "operating_system": {
      "name": "Linux",
      "type": "Desktop",
      "version": "??",
      "version_major": "??",
      "build": "??"
    }
  }
}
```

> [!NOTE]
> The three hostname options behave as follows:
> - `includeHostname`: Returns hostname from IPGeolocation.io's local IP-Hostname database. Fastest option.
> - `includeLiveHostname`: Performs a live DNS lookup. More accurate but adds latency.
> - `includeHostnameFallbackLive`: Checks the local database first; performs a live lookup only if no hostname is found. Best balance of speed and accuracy.
>
> If a hostname cannot be resolved, the `hostname` field returns the queried IP address.

### Include Geo Accuracy Fields
Pass `includeGeoAccuracy: true` to add `accuracy_radius`, `confidence`, and `locality` to the `location` object.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location",
            includeGeoAccuracy: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response (relevant `location` fields shown):
```json
{
  "ip": "91.128.103.196",
  "location": {
    "continent_code": "EU",
    "continent_name": "Europe",
    "country_code2": "SE",
    "country_code3": "SWE",
    "country_name": "Sweden",
    "country_name_official": "Kingdom of Sweden",
    "country_capital": "Stockholm",
    "state_prov": "Stockholms län",
    "state_code": "SE-AB",
    "district": "Stockholm",
    "city": "Stockholm",
    "locality": "Stockholm",
    "accuracy_radius": "9.148",
    "confidence": "high",
    "zipcode": "164 40",
    "latitude": "59.40510",
    "longitude": "17.95510",
    "is_eu": true,
    "country_flag": "https://ipgeolocation.io/static/flags/se_64.png",
    "geoname_id": "9972319",
    "country_emoji": "🇸🇪"
  }
}
```

### Include DMA Code
The DMA (Designated Market Area) code is a US-only field used for marketing and regional targeting. Pass `includeDmaCode: true` to include it.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location",
            includeDmaCode: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response (US IP):
```json
{
  "ip": "107.161.145.197",
  "location": {
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "country_capital": "Washington, D.C.",
    "state_prov": "Pennsylvania",
    "state_code": "US-PA",
    "district": "Philadelphia County",
    "city": "Philadelphia",
    "dma_code": "504",
    "zipcode": "19102",
    "latitude": "39.95258",
    "longitude": "-75.16522",
    "is_eu": false,
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "geoname_id": "9849057",
    "country_emoji": "🇺🇸"
  }
}
```

> [!NOTE]
> `dma_code` will be non-empty only for IPs located in the United States.

### Include Abuse Contact Information
Pass `includeAbuse: true` to add the `abuse` object to the response.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location.city,location.country_name",
            includeAbuse: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "91.128.103.196",
  "location": {
    "city": "Stockholm",
    "country_name": "Sweden"
  },
  "abuse": {
    "route": "91.128.0.0/14",
    "country": "SE",
    "name": "Tele2 IP Registry",
    "organization": "ORG-NCC1-RIPE",
    "kind": "group",
    "address": "Box 62, 16494, Kista, SWEDEN",
    "emails": ["abuse@tele2.com"],
    "phone_numbers": ["+46856264008", " +46856264210"]
  }
}
```

> [!NOTE]
> Adding `includeAbuse` costs **1 additional credit** on top of the base lookup credit, for a total of **2 credits** per request.

### Include Security Information
Pass `includeSecurity: true` to add the `security` object to the geolocation response.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            fields: "location.city,location.country_name",
            includeSecurity: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "2.56.188.34",
  "location": {
    "city": "Dallas",
    "country_name": "United States"
  },
  "security": {
    "threat_score": 80,
    "is_tor": false,
    "is_proxy": false,
    "proxy_provider_names": [],
    "proxy_confidence_score": 0,
    "proxy_last_seen": "",
    "proxy_days_seen_30d": 0,
    "proxy_days_seen_7d": 0,
    "proxy_provider_count_30d": 0,
    "is_residential_proxy": false,
    "is_vpn": true,
    "vpn_provider_names": [],
    "vpn_confidence_score": 70,
    "vpn_last_seen": "",
    "is_relay": false,
    "relay_provider_name": "",
    "is_anonymous": true,
    "is_known_attacker": true,
    "is_bot": false,
    "bot_confidence_score": 0,
    "bot_operator_name": "",
    "bot_type": "",
    "is_known_good_bot": false,
    "bot_last_seen": "",
    "is_spam": false,
    "is_cloud_provider": true,
    "cloud_provider_name": "Clouvider Limited",
    "is_corporate_gateway": false,
    "corporate_gateway_type": "",
    "corporate_gateway_provider_name": ""
  }
}
```

> [!NOTE]
> Adding `includeSecurity` costs **2 additional credits** on top of the base lookup credit, for a total of **3 credits** per request.

### Include All Optional Modules
Pass `includeAll: true` to request every available optional module (`security`, `abuse`, `user_agent`, `hostname`, `geo_accuracy`, `dma_code`) in a single call. Equivalent to passing `include=*` to the API.

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            includeAll: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```

> [!NOTE]
> Using `includeAll` costs **4 API credits** per request: 1 for the base lookup, 2 for the `security` module, and 1 for the `abuse` module.

> [!NOTE]
> All features available on the free plan are also included on paid plans.

---

## IPSecurityAPI Examples
The `IPSecurityAPI` class calls the dedicated `/v3/security` endpoint. `getSecurity()` returns the API response. By default, it includes `ip` and `security`. Use it when you need security data alone. To combine security data with geolocation, use `IPGeolocationAPI` with `includeSecurity: true` instead.

### Basic Security Lookup

```html
<script>
    (async () => {
        const ipSecAPI = new IPSecurityAPI({
            ipAddress: "2.56.188.34",
        });

        const resp = await ipSecAPI.getSecurity();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "2.56.188.34",
  "security": {
    "threat_score": 80,
    "is_tor": false,
    "is_proxy": false,
    "proxy_provider_names": [],
    "proxy_confidence_score": 0,
    "proxy_last_seen": "",
    "proxy_days_seen_30d": 0,
    "proxy_days_seen_7d": 0,
    "proxy_provider_count_30d": 0,
    "is_residential_proxy": false,
    "is_vpn": true,
    "vpn_provider_names": [],
    "vpn_confidence_score": 70,
    "vpn_last_seen": "",
    "is_relay": false,
    "relay_provider_name": "",
    "is_anonymous": true,
    "is_known_attacker": true,
    "is_bot": false,
    "bot_confidence_score": 0,
    "bot_operator_name": "",
    "bot_type": "",
    "is_known_good_bot": false,
    "bot_last_seen": "",
    "is_spam": false,
    "is_cloud_provider": true,
    "cloud_provider_name": "Clouvider Limited",
    "is_corporate_gateway": false,
    "corporate_gateway_type": "",
    "corporate_gateway_provider_name": ""
  }
}
```

### Return Only Specific Security Fields
Use `fields` to limit the response to only the security properties you need.

```html
<script>
    (async () => {
        const ipSecAPI = new IPSecurityAPI({
            ipAddress: "2.56.188.34",
            fields: "security.threat_score,security.is_vpn,security.is_proxy",
        });

        const resp = await ipSecAPI.getSecurity();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response:
```json
{
  "ip": "2.56.188.34",
  "security": {
    "threat_score": 80,
    "is_proxy": true,
    "is_vpn": true
  }
}
```

### Exclude Specific Security Fields
Use `excludes` to return the full `security` object while omitting fields you don't need.

```html
<script>
    (async () => {
        const ipSecAPI = new IPSecurityAPI({
            ipAddress: "2.56.188.34",
            excludes: "security.is_tor,security.is_cloud_provider",
        });

        const resp = await ipSecAPI.getSecurity();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample Response (`is_tor` and `is_cloud_provider` omitted):
```json
{
  "ip": "2.56.188.34",
  "security": {
    "threat_score": 80,
    "is_proxy": false,
    "proxy_provider_names": [],
    "proxy_confidence_score": 0,
    "proxy_last_seen": "",
    "proxy_days_seen_30d": 0,
    "proxy_days_seen_7d": 0,
    "proxy_provider_count_30d": 0,
    "is_residential_proxy": false,
    "is_vpn": true,
    "vpn_provider_names": [],
    "vpn_confidence_score": 70,
    "vpn_last_seen": "",
    "is_relay": false,
    "relay_provider_name": "",
    "is_anonymous": true,
    "is_known_attacker": true,
    "is_bot": false,
    "bot_confidence_score": 0,
    "bot_operator_name": "",
    "bot_type": "",
    "is_known_good_bot": false,
    "bot_last_seen": "",
    "is_spam": false,
    "cloud_provider_name": "Clouvider Limited",
    "is_corporate_gateway": false,
    "corporate_gateway_type": "",
    "corporate_gateway_provider_name": ""
  }
}
```

---

## Error Handling

Inspect the `error_message` field in the response to detect any errors. A missing `error_message` typically indicates a successful request, while its presence signals an issue. The sample below shows the check. The error response under it is what the plugin returns when a request on the free plan asks for security information:

```html
<script>
    (async () => {
        const ipGeoAPI = new IPGeolocationAPI({
            includeSecurity: true,
        });

        const resp = await ipGeoAPI.getGeolocation();

        if (!resp.error_message) {
            console.log(resp);
        } else {
            console.log("Something went wrong while fetching data", resp);
        }
    })();
</script>
```
Sample error response:
```json
{
  "error_message": "IP-hostname lookup, IP-security lookup and user-agent parsing are not supported on your free subscription. These features are available to all paid subscriptions only.",
  "error_status": 401
}
```


> [!NOTE]
> More information about error codes and messages can be found in the [error codes](https://ipgeolocation.io/documentation/ip-location-api.html#error-codes) section of our documentation. For detailed API documentation and additional features, please refer to the official [IPGeolocation.io API documentation](https://ipgeolocation.io/documentation.html).
>
> For details specific to the IP Security API, including security checks and threat intelligence fields, please refer to the [IP Security API documentation](https://ipgeolocation.io/documentation/ip-security-api.html).
