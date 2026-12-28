# IPGeolocation.io Make Integration

## Overview

The [**Make + IP Geolocation**](https://www.make.com/en/integrations/ipgeolocation) integration makes it simple to use the full [**IPGeolocation.io**](https://ipgeolocation.io) APIs inside your Make workflows. You do not need to write code or handle API requests because everything can be automated through clear and simple actions.

With this integration, you can quickly get helpful information about any IP address. This includes location details, network ownership, security risk information, user agent data, time zone details, and even basic astronomy information. You can use this data to improve your workflows, personalize user experiences, and make your automations more secure.

It allows you to automate retrieval of:

- Geolocation information for any IP address
- Threat intelligence and security risk details
- Network ownership and ASN information
- Time zone data and time conversion tools
- Astronomy information such as sunrise and sunset
- User agent details including browser, operating system, and device type

The integration includes **12 Action Modules**, grouped into 6 core categories:

| **Category** | **Module Name (as Shown in Make)** | **What It Returns** |
| --- | --- | --- |
| **Geolocation** | Get IP Geolocation | Country, state, city, ZIP code, coordinates, currency, calling code and ASN, plus ISP details on paid plans, and more |
| **Geolocation** | Get Bulk IP Geolocation | All of that data for up to 50,000 IPs in one request |
| **IP Security** | IP Security Lookup | Threat score, plus VPN, proxy, Tor, bot, spam, known-attacker and cloud-provider flags, provider names and more |
| **IP Security** | Bulk IP Security Lookup | All of that security data for up to 50,000 IPs in one request |
| **Network Intelligence** | Lookup ASN | Owner, type, domain, registry and route counts of any AS number or IP’s network, plus optional IP ranges, peers, upstreams, downstreams and more |
| **Network Intelligence** | Lookup Abuse Contact | Who handles abuse reports for an IP: organization, contact name, emails, phone numbers, postal address and more |
| **Time Services** | Lookup Timezone Information | Current date and time in many formats, UTC offset and daylight saving dates for a time zone, place, IP, coordinates or airport code, and more |
| **Time Services** | Time Conversion | A date and time converted between two time zones, places, coordinates or airport codes, with the difference in hours and minutes |
| **Astronomy** | Lookup Astronomy | Sunrise, sunset, golden hour, twilight, moonrise, moonset, moon phase, sun and moon positions and more, for any place |
| **Astronomy** | Lookup Astronomy Time Series | All of that astronomy data for every day in a date range of up to 90 days |
| **User-Agent Parsing** | Parse User Agent | Browser, engine and operating system with versions, device type and brand, and bot or crawler detection |
| **User-Agent Parsing** | Parse Bulk User Agents | All of that for up to 50,000 user agents in one request |

---

## API Key & Connection Setup

To use IPGeolocation.io with **Make**, you need a valid **API key**. Follow these steps carefully:

### Create or log in to your IPGeolocation.io account

- Go to [IPGeolocation.io](https://ipgeolocation.io/).
- If you don’t have an account, click [**Sign Up**](https://app.ipgeolocation.io/signup) and complete the registration.
- If you already have an account, click [**Sign in**](https://app.ipgeolocation.io/login) and enter your credentials.

### Obtain your API Key

- After logging in, go to your [dashboard](https://app.ipgeolocation.io/dashboard).
- Copy your **API key**. You’ll need it to connect Make with IPGeolocation.io.

### Open Make and create a scenario

- Go to [Make.com](https://www.make.com/) and log in.
- Click **Create a new scenario** from your dashboard.
- You will see a canvas where you can add modules (actions that perform tasks).

### Add an IPGeolocation module

- Click the **+** button to add a module.
- Search for **IPGeolocation** in the module search bar.
- Select a module (e.g., **Get IP Geolocation** or **IP Security Lookup**).

### Set up the connection

- In the module settings, find the **Connection** field and click **Add**.
- Enter a descriptive **Connection Name** (for example, “IPGeolocation.io”).
- Paste the **API key** you copied earlier into the required field.
- Click **Save** to authenticate the connection.

![API key connection setup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/setup-connection.png)

### Test the connection

- Make will attempt to connect using your API key.
- If successful, the module will show a green checkmark or confirmation.
- If there’s an error, double-check your API key and make sure it’s active and valid for the plan you’re using.

![Connection test in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/test-connection.png)

### Use your connection

- Once connected, this API key is available for **all IPGeolocation modules** in your Make scenarios.
- You can now use it to perform actions like **Get IP Geolocation**, **Parse User Agent**, or **Get Bulk IP Geolocation**, depending on your API plan.

---

## Actions Availability across our Plans

We offer a **free Developer plan** and **paid plans**.

The availability of actions depends on the plan you are subscribed to. The following table provides a detailed overview of which actions are included in each plan, helping you quickly identify the plan that suits your needs.

| **Module Name (as Shown in Make)** | **Free** | **Paid** |
|--------|----------|---------|
| Get IP Geolocation | ✔ | ✔ |
| Get Bulk IP Geolocation | ✖ | ✔ |
| IP Security Lookup | ✖ | ✔ |
| Bulk IP Security Lookup | ✖ | ✔ |
| Lookup ASN | ✖ | ✔ |
| Lookup Abuse Contact | ✖ | ✔ |
| Lookup Astronomy | ✔ | ✔ |
| Lookup Astronomy Time Series | ✔ | ✔ |
| Lookup Timezone Information | ✔ | ✔ |
| Time Conversion | ✔ | ✔ |
| Parse User Agent | ✖ | ✔ |
| Parse Bulk User Agents | ✖ | ✔ |


For full pricing details and to choose your plan, see the [pricing page](https://ipgeolocation.io/pricing.html).

---

## Modules

Below is a structured reference of all modules in this integration.

### **Geolocation**

**Get IP Geolocation**

Retrieves full geolocation data of a single IPv4/IPv6.

- **Input:** IP Address
- **Outputs:** location.country_name, location.city, location.latitude, location.longitude and [many more](https://ipgeolocation.io/documentation/ip-location-api.html#location-json-object-reference)

**Get Bulk IP Geolocation**

Retrieves geolocation for up to 50,000 IPs per request.

- **Input:** Array of IPs
- **Outputs:** Collection of geolocation objects

![IP geolocation lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/ip-geolocation.png)

### **Security**

**IP Security Lookup**

Security insights such as proxy, VPN, Tor, threat score, cloud and proxy providers.

- **Input:** IP Address
- **Outputs:** security.is_proxy, security.is_vpn, security.threat_score, security.is_cloud_provider and [more security fields](https://ipgeolocation.io/documentation/ip-security-api.html#security-json-object-reference)

**Bulk IP Security Lookup**

Security assessment for multiple IPs.

- **Input:** Array of IPs
- **Outputs:** Collection of [security data](https://ipgeolocation.io/documentation/ip-security-api.html#security-json-object-reference)

![IP security lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/ip-security.png)

### **Network Intelligence**

**Lookup ASN**

Provides a simple way to retrieve accurate information about an Autonomous System Number (ASN) and its associated IPv4 and IPv6 address ranges.

- **Input:** IP or ASN number
- **Outputs:** asn.as_number, asn.organization and [more ASN fields](https://ipgeolocation.io/documentation/asn-api.html#reference-to-asn-api-response)

![ASN lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/asn.png)

**Lookup Abuse Contact**

Includes the contact's name, organization, kind (group or individual), postal address, emails and phone numbers. This information helps identify the entity responsible for handling abuse reports.

- **Input:** IP Address
- **Outputs:** abuse.emails, abuse.kind and [more abuse contact fields](https://ipgeolocation.io/documentation/ip-abuse-contact-api.html#reference-to-abuse-contact-api-response)

![IP abuse contact lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/abuse.png)

### **Time Services**

The free **Time Zone API** and **Time Conversion API** provide date and time information such as current time, date in various formats, week, month, year, Unix timestamps, UTC/GMT offset and daylight saving time from time zone name, any IPv4 or IPv6 address or geolocation coordinates, IATA code, ICAO code, or UN/LOCODE.

**Lookup Timezone Information**

It can be consumed with the following input variations:

- For a Time Zone Name
- For any Address (preferably, city address)
- For Location Coordinates (latitude & longitude)
- For any IP address
- For any IATA code
- For any ICAO code
- For any UN/LOCODE
- **Outputs:** time_zone.name, time_zone.current_time, time_zone.date_time_wti and [more time zone fields](https://ipgeolocation.io/documentation/timezone-api.html#reference-to-time-zone-api-response)

![Time zone lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/timezone.png)

**Time Conversion**

Converts a time from one of the following options:

- Convert Time using Time Zone Names
- Convert Time using Location
- Convert Time using Coordinates
- Convert Time using IATA codes
- Convert Time using ICAO codes
- Convert Time using UN/LOCODEs

**Output:** Converted [date/time](https://ipgeolocation.io/documentation/timezone-api.html#reference-to-time-conversion-api-response)

![Time conversion in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/time-conversion.png)

### **Astronomy**

Provides timings for sunrise, sunset, moonrise, moonset, sun azimuth, moon azimuth, sun altitude, moon altitude, sun distance from Earth and moon distance from Earth.

**Lookup Astronomy**

- **Outputs:** astronomy.sunrise, astronomy.sunset, astronomy.moon_phase and [many more.](https://ipgeolocation.io/documentation/astronomy-api.html#reference-to-astronomy-api-response)

![Astronomy lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/astronomy.png)

**Lookup Astronomy Time Series**

- **Outputs:** Daily astronomy data for a defined date range.

![Astronomy date-range lookup in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/astronomy-timeseries.png)

### **User-Agent Parsing**

Provides detailed client system information, allowing for the detection of bots, crawlers, and potential attackers.

**Parse User Agent**

- **Input:** User agent string
- **Outputs:** provides name, device and [operating system information](https://ipgeolocation.io/documentation/user-agent-api.html#reference-to-user-agent-api-response).

![User agent parsing in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/user-agent.png)

**Parse Bulk User Agents**
- **Input:** Array of User agent strings
- **Outputs:** Collection of parsed user agent objects

![Bulk user agent parsing in Make](https://static.ipgeolocation.io/web-assets/images/integrations/make/bulk-user-agent.png)

---

## Popular IPGeolocation.io Workflows (Make.com)

IPGeolocation.io provides ready-made automation templates on Make.com to help you quickly integrate IP intelligence into your workflows without coding.

---

### Enrich Google Sheets with IPGeolocation.io Data

**Overview:**  
This [workflow](https://www.make.com/en/templates/18255-enrich-google-sheets-with-ipgeolocation-io-data) automatically enriches IP addresses stored in Google Sheets with detailed geolocation data from IPGeolocation.io.

**What it does:**
- Reads IP addresses from a Google Sheet
- Fetches geolocation data (country, region, city, coordinates, ISP, etc.)
- Updates the same sheet with enriched information

**Use Cases:**
- Lead enrichment
- User analytics
- Data cleanup and validation
- Location-based reporting

**Benefits:**
- No manual lookup required
- Real-time data enrichment inside spreadsheets
- Easy integration with existing Google Sheets workflows

---

### Get Email Alerts for High-Risk IP Addresses

**Overview:**  
This [automation](https://www.make.com/en/templates/18227-get-email-alerts-for-high-risk-ip-addresses) monitors IP addresses and sends email alerts when a high-risk or suspicious IP is detected.

**What it does:**
- Analyzes IP reputation and risk signals
- Identifies potentially malicious or suspicious IP addresses
- Sends instant email notifications when risk is detected

**Use Cases:**
- Security monitoring
- Fraud detection
- Abuse prevention
- Real-time threat alerts

**Benefits:**
- Early detection of suspicious activity
- Automated security notifications
- Helps protect systems and users proactively

---



## Use Cases

Some of the most common use cases are provided as follows.

### **E‑commerce Fraud & Network Vetting**

**Modules:** IP Security Lookup, Lookup Abuse Contact, Lookup ASN

**Scenario:** Validate order IPs before processing.

- Trigger: Shopify/WooCommerce detects new order.
- Step 1: IP Security Lookup: Check proxy/VPN.
- Step 2: Lookup ASN: Find ISP & organization.
- Filter: Only proceed if *not* proxy AND not cloud provider.
- If high-risk: Tag the order “Fraud Review”

---

### **Personalized Content & Time‑Aware Scheduling**

**Modules:** Get IP Geolocation, Lookup Timezone Information, Time Conversion

**Scenario:** Send newsletter at **10 AM local time**.

- Step 1: Get IP Geolocation: Get currency + country.
- Step 2: Lookup Timezone Information: Get exact time zone.
- Step 3: Time Conversion: Convert 10:00 on the intended send date from the recipient's IANA time zone to the scheduler's time zone (UTC in this example).
- Step 4: Email tool: Schedule the message for that converted time.

---

### **Bulk Data Enrichment & Reporting**

**Modules:** Get Bulk IP Geolocation, Bulk IP Security Lookup, Array Aggregator, Iterator

**Scenario:** Enrich 5,000+ IPs with location + threat scoring.

- Fetch rows from Google Sheets.
- Aggregate IPs into an array.
- Bulk lookup for location and security.
- Iterate results.
- Update rows with new fields: city, country_name, threat_score.

---

### **Astronomy‑Based IoT Scheduling**

**Modules:** Lookup Astronomy, Lookup Astronomy Time Series

**Scenario:** Automate IoT actions based on sunrise, sunset, moon phase.

- Daily schedule at midnight.
- Lookup Astronomy: Get sunrise & moon phase.
- Save results in Data Store/Airtable.
- IoT app triggers actions after sunrise.
