# IPGeolocation.io + Pipedream Integration

## Overview

Automate IP intelligence workflows using IPGeolocation.io's full suite of APIs directly inside [Pipedream](https://pipedream.com/apps/ipgeolocation). No custom HTTP requests, no glue code: just configure an action and go.

[IPGeolocation.io](https://ipgeolocation.io) is an enterprise-grade IP intelligence platform used by 700,000+ developers. It provides real-time data on geolocation, security threats, ASN details, time zone, astronomy, abuse contacts, and user-agent parsing, all through a single, fast API with a 99.99% uptime SLA.

The Pipedream integration exposes **12 ready-to-use actions** that map directly to IPGeolocation.io's API v3 endpoints. You can drop these actions into any Pipedream workflow to enrich data, detect fraud, personalize experiences, automate security responses, and more.

**API Version:** v3

---

## Getting Started

### Get your API key

1. Sign up at [IPGeolocation.io](https://app.ipgeolocation.io/signup). A free plan is available with 1,000 credits a day, reset at 00:00 UTC.
2. After logging in, copy your **API key** from the dashboard.

### Connect IPGeolocation.io to Pipedream

**1.** Open [Pipedream](https://pipedream.com) and create a new workflow (or open an existing one).

**2.** Add a new step and search for **IPGeolocation**. 

![Adding an IPGeolocation.io step in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/add-ipgeolocation-step.png)

**3.** Click **Connect Account** and paste your API key when prompted.

![Adding an IPGeolocation.io account in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/add-connection.png)

**4.** Your account is now linked and ready to use across all 12 actions.

### Add an action

Select any of the actions listed below, configure the required fields, and deploy your workflow. Each action returns a structured JSON response that can be referenced by downstream steps using Pipedream's `steps` object.

![Available IPGeolocation.io actions in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/all-actions.png)

---

## Actions Availability across our Plans

We offer a **free Developer plan** and **paid plans**.

The availability of actions depends on the plan you are subscribed to. The following table provides a detailed overview of which actions are included in each plan, helping you quickly identify the plan that suits your needs.

| **Action** | **Free** | **Paid** |
| --- | --- | --- |
| **Get IP Geolocation** | ✔ | ✔ |
| **Get Bulk IP Geolocation** | ✖ | ✔ |
| **Get IP Security** | ✖ | ✔ |
| **Get Bulk IP Security** | ✖ | ✔ |
| **Get ASN Details** | ✖ | ✔ |
| **Get Abuse Contact** | ✖ | ✔ |
| **Get Astronomy Data** | ✔ | ✔ |
| **Get Astronomy Time Series** | ✔ | ✔ |
| **Get Timezone** | ✔ | ✔ |
| **Convert Timezone** | ✔ | ✔ |
| **Parse User Agent** | ✖ | ✔ |
| **Parse Bulk User Agents** | ✖ | ✔ |

For full pricing details and to choose your plan, see the [pricing page](https://ipgeolocation.io/pricing.html).

---

## Available Actions

### Get IP Geolocation

- **Endpoint:** `GET /v3/ipgeo`

Looks up geolocation data for a single IPv4 or IPv6 address (or domain). Returns country, city, state, coordinates, time zone, currency, ASN, and more depending on your plan.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Address or Domain | No | Leave blank to look up the caller's IP |
| Fields | No | Comma-separated list of fields to include in the response |
| Exclude Fields | No | Fields to omit from the response |
| Language | No | Response language |
| Include Modules | No | Additional modules to include (e.g., `security`, `hostname`, `abuse`, `user_agent`, `geo_accuracy`, `dma_code`). `user_agent` parses the User-Agent header of the API request, which Pipedream sends, not your visitor’s browser. To parse a visitor’s user agent, use the Parse User Agent action. |

![IP geolocation lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-geolocation.png)

> [!NOTE]
> For more information, see [IP Geolocation API Documentation](https://ipgeolocation.io/documentation/ip-location-api.html).

**Example use case:** Enrich a new signup event with the user's country and time zone before writing to your CRM.

```javascript
// Reference the result in a downstream step
const country = steps.get_geolocation.$return_value.location.country_name;
const timezone = steps.get_geolocation.$return_value.time_zone.name;
```

---

### Get Bulk IP Geolocation

- **Endpoint:** `POST /v3/ipgeo-bulk`
- **Availability:** **Paid Plans**

Enriches up to **50,000 IP addresses or domains** in a single request. Ideal for batch processing log files, user tables, or event streams.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Addresses or Domains | Yes | Array of IPs/domains (max 50,000) |
| Fields | No | Fields to include in the response |
| Exclude Fields | No | Fields to omit from the response |
| Language | No | Response language (default: `en`) |
| Include Modules | No | Additional modules to include (e.g., `security`, `hostname`, `abuse`, `user_agent`, `geo_accuracy`, `dma_code`) (Paid plans only). `user_agent` parses the User-Agent header of the API request, which Pipedream sends, not your visitor’s browser. To parse a visitor’s user agent, use the Parse User Agent action. |

![Bulk IP geolocation lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-bulk-geolocation.png)

> [!NOTE]
> For more information, see [Bulk Geolocation API Documentation](https://ipgeolocation.io/documentation/ip-location-api.html#bulk-ip-geolocation-lookup-api).

**Example use case:** Nightly enrichment of a database table of raw IP addresses from your access logs.

---

### Get IP Security

- **Endpoint:** `GET /v3/security`
- **Availability:** **Paid Plans**

Returns threat intelligence for a single IP: VPN/proxy/Tor detection, bot flags, threat score, spam indicators, and cloud provider identification.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Address | No | Leave blank to check the caller's IP |
| Fields | No | Only include these fields in the response |
| Exclude Fields | No | Fields to omit from the response |

![IP security lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-ip-security.png)

> [!NOTE]
> For more information, see [IP Security API Documentation](https://ipgeolocation.io/documentation/ip-security-api.html).

**Example use case:** Block or flag a login attempt if the IP has a high threat score or is detected as a known proxy.

```javascript
const security = steps.get_ip_security.$return_value.security;
if (security.threat_score >= 80 || security.is_proxy) {
  // trigger alert or deny action
}
```

---

### Get Bulk IP Security

- **Endpoint:** `POST /v3/security-bulk`
- **Availability:** **Paid Plans**

Runs threat intelligence checks on up to **50,000 IP addresses** at once. Returns per-IP security signals including VPN/proxy/Tor flags, threat scores, and bot detection.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Addresses | Yes | Array of IPs (max 50,000) |
| Fields | No | Fields to include in the response |
| Exclude Fields | No | Fields to omit from the response |

![Bulk IP security lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-bulk-ip-security.png)

> [!NOTE]
> For more information, see [IP Security API Documentation](https://ipgeolocation.io/documentation/ip-security-api.html#bulk-ip-security-lookup-endpoint).

**Example use case:** Screen a list of IPs from a suspicious traffic spike for proxy/VPN usage before taking automated action.

---

### Get ASN Details

- **Endpoint:** `GET /v3/asn`
- **Availability:** **Paid Plans**

Returns Autonomous System Number (ASN) data including AS number, organization name, IP ranges, peering info, and WHOIS details. Accepts an IP address or ASN number.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Address | No | IP to look up ASN for |
| ASN | No | ASN number (e.g., `AS15169`) |
| Fields | No | Fields to include only in the response |
| Exclude Fields | No | Fields to omit from the response |
| Include Modules | No | Additional modules to include (e.g., `routes`, `peers`, `whois_response`, `downstreams`, `upstreams`) |

![ASN lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-asn.png)


> [!NOTE]
> For more information, see [ASN API Documentation](https://ipgeolocation.io/documentation/asn-api.html).


**Example use case:** Identify whether traffic is coming from a known cloud provider or hosting ASN to flag automated requests.

---

### Get Abuse Contact

- **Endpoint:** `GET /v3/abuse`
- **Availability:** **Paid Plans**

Retrieves the abuse contact information registered for an IP address, including the responsible organization, email addresses, and phone numbers.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Address | No | IP to look up; defaults to caller's IP |
| Fields | No | Fields to include only in the response |
| Exclude Fields | No | Fields to omit from the response |

![IP abuse contact lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-abuse-contact.png)

> [!NOTE]
> For more information, see [Abuse Contact API Documentation](https://ipgeolocation.io/documentation/ip-abuse-contact-api.html).

**Example use case:** Automatically compose and send an abuse report email when your WAF detects a repeated attacker IP.

```javascript
const abuse = steps.get_abuse_contact.$return_value.abuse;
// abuse.emails[0] → abuse contact email
// abuse.name      → abuse contact or role name
// abuse.organization → responsible organization (can be empty)
```

---

### Get Timezone

- **Endpoint:** `GET /v3/timezone`

Looks up time zone data for a location specified by IP address, coordinates, time zone name, city name, IATA airport code, ICAO code, or UN/LOCODE. Returns current time, UTC offset, DST status, and more.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| IP Address | No | IP to resolve time zone for |
| Timezone Name | No | e.g., `America/New_York` |
| Latitude | No | Must be paired with Longitude |
| Longitude | No | Must be paired with Latitude |
| Location | No | City/country string (e.g., `London, UK`) |
| IATA Code | No | Airport IATA code (e.g., `JFK`) |
| ICAO Code | No | Airport ICAO code (e.g., `KJFK`) |
| UN/LOCODE | No | UN/LOCODE (e.g., `USNYC`) |

![Time zone lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-timezone.png)

> [!NOTE]
> For more information, see [Time Zone API Documentation](https://ipgeolocation.io/documentation/timezone-api.html). 

**Example use case:** Detect a user's local time zone from their IP on signup and pre-fill it in their account preferences.

---

### Convert Timezone

- **Endpoint:** `GET /v3/timezone/convert`

Converts a date/time from one time zone (or location) to another. Accepts time zone names, coordinates, city names, IATA codes, ICAO codes, or UN/LOCODEs as selectors for both the source and destination.

**Inputs**

| Field | API Parameter | Required | Description |
|-------|--------------|----------|-------------|
| Time to Convert | `time` | No | Datetime to convert, in `yyyy-MM-dd HH:mm` or `yyyy-MM-dd HH:mm:ss` format. Omit to convert the current time |
| **Mode 1: Timezone Names** | | | |
| From Timezone | `tz_from` | Conditional | Source IANA time zone name (e.g., `America/Argentina/Catamarca`) |
| To Timezone | `tz_to` | Conditional | Destination IANA time zone name (e.g., `Asia/Kabul`) |
| **Mode 2: Coordinates** | | | |
| From Latitude | `lat_from` | Conditional | Source latitude (-90 to 90) |
| From Longitude | `long_from` | Conditional | Source longitude (-180 to 180) |
| To Latitude | `lat_to` | Conditional | Destination latitude (-90 to 90) |
| To Longitude | `long_to` | Conditional | Destination longitude (-180 to 180) |
| **Mode 3: Location Addresses** | | | |
| From Location | `location_from` | Conditional | Source city/address string (e.g., `New York, USA`) |
| To Location | `location_to` | Conditional | Destination city/address string (e.g., `Lahore, Pakistan`) |
| **Mode 4: IATA Codes** | | | |
| From IATA | `iata_from` | Conditional | Source 3-letter airport IATA code (e.g., `DXB`) |
| To IATA | `iata_to` | Conditional | Destination 3-letter airport IATA code (e.g., `LHR`) |
| **Mode 5: ICAO Codes** | | | |
| From ICAO | `icao_from` | Conditional | Source 4-letter airport ICAO code (e.g., `YSSY`) |
| To ICAO | `icao_to` | Conditional | Destination 4-letter airport ICAO code (e.g., `ZBAA`) |
| **Mode 6: UN/LOCODEs** | | | |
| From LOCODE | `locode_from` | Conditional | Source 5-character UN/LOCODE (e.g., `PKISB`) |
| To LOCODE | `locode_to` | Conditional | Destination 5-character UN/LOCODE (e.g., `USNYC`) |

> [!NOTE]
> You must provide exactly one complete mode pair: both the `_from` and `_to` fields for the chosen mode. Providing only one side of a pair (e.g., `tz_from` without `tz_to`) will return a `400 Bad Request` error. For coordinates mode, all four fields (`lat_from`, `long_from`, `lat_to`, `long_to`) are required together.



![Time conversion in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/convert-timezone.png)

> [!NOTE]
> For more information, see [Time Conversion API Documentation](https://ipgeolocation.io/documentation/timezone-api.html#convert-time-between-time-zones).

**Example use case:** Schedule a meeting notification by converting HQ local time to each participant's time zone before sending calendar invites.

---

### Parse User Agent

- **Endpoint:** `POST /v3/user-agent`
- **Availability:** **Paid Plans**

Parses a single user agent string and returns structured data: browser name, version, device type, brand, CPU, operating system, and rendering engine.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| User Agent String | Yes | The raw UA string to parse |

![User agent parsing in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/parse-user-agent.png)

> [!NOTE]
> For more information, see [User Agent API Documentation](https://ipgeolocation.io/documentation/user-agent-api.html).

**Example use case:** Segment analytics by device type (mobile vs. desktop) or browser to identify UX issues for specific environments.

```javascript
const ua = steps.parse_user_agent.$return_value;
// ua.name              → "Chrome"
// ua.device.type       → "Desktop"
// ua.operating_system.name → "Mac OS"
```

---

### Parse Bulk User Agents

- **Endpoint:** `POST /v3/user-agent-bulk`
- **Availability:** **Paid Plans**

Parses up to **50,000 user agent strings** in a single request. Returns the same structured breakdown as the single-UA action for each entry.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| User Agent Strings | Yes | Array of UA strings (max 50,000) |

![Bulk user agent parsing in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/parse-bulk-user-agents.png)

> [!NOTE]
> For more information, see [User Agent API Documentation](https://ipgeolocation.io/documentation/user-agent-api.html#parse-bulk-user-agent-strings).

**Example use case:** Batch-analyze a day's worth of raw request logs to classify traffic by browser and device before loading into your analytics warehouse.

---

### Get Astronomy Data

- **Endpoint:** `GET /v3/astronomy`

Returns sunrise, sunset, moonrise, moonset, solar noon, and moon phase for a given location and date. Location can be specified by IP address, coordinates, or city name.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| Date | No | Defaults to today (`YYYY-MM-DD`) |
| IP Address | No | Resolve location from IP |
| Latitude | No | Must be paired with Longitude |
| Longitude | No | Must be paired with Latitude |
| Location | No | City/country string |
| Timezone | No | Time zone for result times |
| Language | No | Response language (defaults to `en`) |

![Astronomy lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-astronomy.png)

> [!NOTE]
> For more information, see [Astronomy API Documentation](https://ipgeolocation.io/documentation/astronomy-api.html).

**Example use case:** Power an outdoor scheduling app by fetching sunrise/sunset times for a user's detected location before confirming booking slots.

---

### Get Astronomy Time Series

- **Endpoint:** `GET /v3/astronomy/timeSeries`

Returns astronomy data (sunrise, sunset, moonrise, moonset, moon phase) for every day within a specified date range, up to **90 days**.

**Inputs**

| Field | Required | Description |
|-------|----------|-------------|
| Start Date | Yes | Range start (`YYYY-MM-DD`) |
| End Date | Yes | Range end (`YYYY-MM-DD`, max 90 days from start) |
| IP Address | No | Resolve location from IP |
| Latitude | No | Must be paired with Longitude |
| Longitude | No | Must be paired with Latitude |
| Location | No | City/country string |
| Timezone | No | Time zone for result times |
| Language | No | Response language |

![Astronomy date-range lookup in Pipedream](https://static.ipgeolocation.io/web-assets/images/integrations/pipedream/get-astronomy-timeseries.png)

> [!NOTE]
> For more information, see [Astronomy Time Series API Documentation](https://ipgeolocation.io/documentation/astronomy-api.html#time-series-lookup).

**Example use case:** Pre-generate a three-month calendar of golden-hour photography windows for a given location and export to a spreadsheet via Google Sheets.

---

## Referencing Results in Pipedream

Every action's JSON response is accessible in downstream steps via `steps.<action_name>.$return_value`. Some common paths:

| What you want | Path |
|---|---|
| Country name | `steps.get_geolocation.$return_value.location.country_name` |
| City | `steps.get_geolocation.$return_value.location.city` |
| Time zone name | `steps.get_geolocation.$return_value.time_zone.name` |
| Is EU visitor | `steps.get_geolocation.$return_value.location.is_eu` |
| Currency code | `steps.get_geolocation.$return_value.currency.code` |
| Calling code | `steps.get_geolocation.$return_value.country_metadata.calling_code` |
| Threat score | `steps.get_ip_security.$return_value.security.threat_score` |
| Is VPN | `steps.get_ip_security.$return_value.security.is_vpn` |
| Is Tor | `steps.get_ip_security.$return_value.security.is_tor` |
| ASN number | `steps.get_asn.$return_value.asn.as_number` |
| ASN org | `steps.get_asn.$return_value.asn.organization` |
| Abuse email | `steps.get_abuse_contact.$return_value.abuse.emails[0]` |
| Sunrise | `steps.get_astronomy.$return_value.astronomy.sunrise` |
| Moon phase | `steps.get_astronomy.$return_value.astronomy.moon_phase` |
| Converted time | `steps.convert_timezone.$return_value.converted_time` |
| Hour difference | `steps.convert_timezone.$return_value.diff_hour` |
| Browser name | `steps.parse_user_agent.$return_value.name` |
| Device type | `steps.parse_user_agent.$return_value.device.type` |
| OS name | `steps.parse_user_agent.$return_value.operating_system.name` |

---

## Example Workflows

### Fraud detection on new signups

**Trigger:** New row in database (e.g., Supabase, Airtable)  
**Steps:**
1. **Get IP Geolocation**: enrich with country and city
2. **Get IP Security**: check threat score, proxy/VPN flags
3. **Conditional branch**: if `threat_score >= 45`, send a Slack alert and flag the record; otherwise continue onboarding

### Nightly log enrichment

**Trigger:** Schedule (daily at midnight)  
**Steps:**
1. Fetch raw IP list from your data warehouse (e.g., BigQuery, Snowflake)
2. **Get Bulk IP Geolocation**: enrich all IPs with location and ASN
3. Write enriched records back to the warehouse

### Localized email scheduling

**Trigger:** New subscriber added to mailing list  
**Steps:**
1. **Get Timezone** (by IP): detect subscriber's local time zone
2. **Convert Timezone**: convert your send time from UTC to local time
3. Schedule the email send via your ESP (e.g., Mailchimp, SendGrid)

---

## API Limits & Best Practices

- **Free Developer plan** includes 1,000 credits per day.
- **Astronomy time series** date ranges are capped at 90 days per request.
- **Bulk actions** are capped at 50,000 entries per request. Pipedream will throw a validation error before the request is sent if this limit is exceeded.
- Only paid plan subscriptions can receive responses in languages other than English. On the free plan, responses are in English only. If a language other than English is specified in the `Language` parameter while using an API key on the free plan, the request will result in a `401 (Unauthorized)` response.
- When using coordinate-based lookups (Get Timezone, Get Astronomy Data and Get Astronomy Time Series), always provide **both** Latitude and Longitude together.
- For Convert Timezone, use the **same selector type** for source and destination (e.g., both as time zone names or both as coordinates) to avoid validation errors.
- For best performance and lower latency, use the **Fields** parameter to request only the data fields your workflow actually needs.

---

## Troubleshooting

**`401 Unauthorized`**: Your API key is invalid or missing. Re-connect your IPGeolocation.io account in Pipedream's credentials settings and verify the key is active in your [dashboard](https://app.ipgeolocation.io/dashboard).

**`429 Too Many Requests`**: Your credits are used up (the free plan's daily limit, or a paid plan's credits with overage off or its cap reached). Upgrade your plan or wait until the next billing cycle. For more information, see [Pricing](https://ipgeolocation.io/pricing.html).

**`400 Bad Request`**: One or more inputs are invalid. Common causes include: providing only one of Latitude/Longitude, invalid IP address, specifying mismatched selector types in Convert Timezone, or passing an invalid date format (use `YYYY-MM-DD` where specified).

**Bulk limit exceeded**: The Pipedream action validates array size before sending the request. Ensure your input array does not exceed 50,000 entries.

**Empty or unexpected response fields**: Some fields/modules (e.g., `security`, `hostname`, `abuse`, `user_agent`, `geo_accuracy`, `dma_code` for `Get IP Geolocation` action and `routes`, `peers`, `whois_response`, `downstreams`, `upstreams` for `Get ASN Details` action) are only available on paid plans. Check your plan tier and enable the relevant modules using the **Include Modules** field.

For additional help, contact [support](mailto:support@ipgeolocation.io) or visit the [IPGeolocation.io documentation](https://ipgeolocation.io/documentation.html).

---

## Resources

- [IPGeolocation.io API Documentation](https://ipgeolocation.io/documentation.html)
- [Pipedream App Page](https://pipedream.com/apps/ipgeolocation)
- [IPGeolocation.io Pricing](https://ipgeolocation.io/pricing.html)
- [Sign Up for Free](https://app.ipgeolocation.io/signup)
