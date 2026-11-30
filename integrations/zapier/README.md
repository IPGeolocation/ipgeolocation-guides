# IPGeolocation.io Zapier Integration

## Overview

The [Zapier + IPGeolocation.io](https://zapier.com/apps/ipgeolocationio/integrations) integration makes it simple to use the full [**IPGeolocation.io v3**](https://ipgeolocation.io) APIs inside your Zap workflows. You do not need to write code or handle API requests because everything can be automated through clear and simple actions.

With this integration, you can quickly get helpful information about any IP address. This includes location details, network ownership, security risk information, user agent data, time zone details, and even basic astronomy information. You can use this data to improve your workflows, personalize user experiences, and make your automations more secure.

It allows you to automate retrieval of:

- Geolocation information for any IP address
- Threat intelligence and security risk details
- Network ownership and ASN information
- Time zone data and time conversion tools
- Astronomy information such as sunrise and sunset
- User agent details including browser, operating system, and device type

The integration includes **12 actions**, grouped into 6 core categories:

| **Category** | **Actions** |
| --- | --- |
| **Geolocation** | Find Geolocation Information, Find Bulk IP Geolocation |
| **IP Security** | Find IP Security, Find Bulk IP Security |
| **Network Intelligence** | Find ASN Information, Find Abuse Information |
| **Time Services** | Find Timezone Information, Find Time Conversion |
| **Astronomy** | Find Astronomy Information, Find Astronomy Timeseries Information |
| **User-Agent Parsing** | Find User Agent, Find Bulk User Agents |

## API Key & Connection Setup

To use IPGeolocation.io with **Zapier**, you need a valid **API Key**. Follow these steps carefully:

### Create or log in to your IPGeolocation.io account

- Go to [IPGeolocation.io](https://ipgeolocation.io/).
- If you don’t have an account, click [**Sign Up**](https://app.ipgeolocation.io/signup) and complete the registration.
- If you already have an account, click [**Sign in**](https://app.ipgeolocation.io/login) and enter your credentials.

### Obtain your API Key

- After logging in, go to your [dashboard](https://app.ipgeolocation.io/dashboard).
- Copy your **API Key** — you’ll need it to connect Zapier with IPGeolocation.io.

### Open Zapier and create a zap

- Go to [zapier.com](https://www.zapier.com/) and log in.
- Click **Create a new zap** from your dashboard.
- You will see the Zap editor, where you add a trigger and the action steps that run after it.

### Add an IPGeolocation.io action

- In the Zap editor, add an **Action** step.
- Search for **IPGeolocation.io** and select the app.
- Choose the action event you want to run (e.g., **Find Geolocation Information** or **Find IP Security**).

![Adding IPGeolocation.io to a Zap in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/add-ipgeolocation.png)

### Set up the connection

- In the **Account** field, sign in or select your connected IPGeolocation.io account.
- Paste the **API Key** you copied earlier into the required field.
- Click **Yes, Continue to IPGeolocation.io** to authenticate the connection.

![API key connection setup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/setup-connection.png)

### Test the connection

- Zapier will attempt to connect using your API Key.
- If successful, the popup will close and you may proceed with the actions.
- If there’s an error, double-check your API Key and make sure it’s active and valid for the plan you’re using.

![Connection test in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/test-connection.png)

### Use your connection

- Once connected, this API Key is available for **all IPGeolocation.io actions** in your Zaps.
- You can now use it to perform actions like **Find Geolocation Information**, **Find User Agent**, or **Find** **Bulk IP Geolocation**, depending on your API plan.

---

## Actions Availability across our Plans

We offer a **free Developer plan** and **paid plans**.

The availability of actions depends on the plan you are subscribed to. The following table provides a detailed overview of which actions are included in each plan, helping you quickly identify the plan that suits your needs.

| **Action** | **Free** | **Paid** |
| --- | --- | --- |
| **Find Geolocation Information** | ✔ | ✔ |
| **Find Bulk IP Geolocation** | ✖ | ✔ |
| **Find IP Security** | ✖ | ✔ |
| **Find Bulk IP Security** | ✖ | ✔ |
| **Find ASN Information** | ✖ | ✔ |
| **Find Abuse Information** | ✖ | ✔ |
| **Find Astronomy Information** | ✔ | ✔ |
| **Find Astronomy Timeseries Information** | ✔ | ✔ |
| **Find Timezone Information** | ✔ | ✔ |
| **Find Time Conversion** | ✔ | ✔ |
| **Find User Agent** | ✖ | ✔ |
| **Find Bulk User Agents** | ✖ | ✔ |

For full pricing details and to choose your plan, see the [pricing page](https://ipgeolocation.io/pricing.html).

---

## Actions

Below is a structured reference of all actions in this integration.

### **Geolocation**

**Get IP Geolocation**

Retrieves full geolocation data of a single IPv4/IPv6.

- **Input:** IP Address
- **Outputs:** country_name, city, latitude, longitude, zipcode and [many more](https://ipgeolocation.io/documentation/ip-location-api.html#location-json-object-reference)

**Get Bulk IP Geolocation**

Retrieves geolocation for up to 50,000 IPs per request.

- **Input:** Array of IPs
- **Outputs:** Collection of geolocation objects

![IP geolocation lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/ip-geolocation.png)

### **Security**

**IP Security Lookup**

Security insights such as proxy, VPN, Tor, Relay, threat score, cloud and proxy providers.

- **Input:** IP Address
- **Outputs:** security.is_proxy, security.is_vpn, security.is_relay, security.is_tor, security.threat_score, security.is_cloud_provider and [more security fields](https://ipgeolocation.io/documentation/ip-security-api.html#security-json-object-reference)

**Bulk IP Security Lookup**

Security assessment for multiple IPs.

- **Input:** Array of IPs
- **Outputs:** Collection of [security data](https://ipgeolocation.io/documentation/ip-security-api.html#security-json-object-reference)

![IP security lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/ip-security.png)

### **Network Intelligence**

**Lookup ASN**

Provides a simple way to retrieve accurate information about an Autonomous System Number (ASN) and its associated IPv4 and IPv6 address ranges.

- **Input:** IP or ASN number
- **Outputs:** asn.as_number, asn.organization and [more ASN fields](https://ipgeolocation.io/documentation/asn-api.html#reference-to-asn-api-response)

![ASN lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/asn.png)

**Lookup Abuse Contact Information**

Includes the contact's name, organization, kind (group or individual), postal address, emails and phone numbers. This information helps identify the entity responsible for handling abuse reports.

- **Input:** IP Address
- **Outputs:** abuse.emails, abuse.kind and [more abuse contact fields](https://ipgeolocation.io/documentation/ip-abuse-contact-api.html#reference-to-abuse-contact-api-response)

![IP abuse contact lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/abuse.png)

### **Time Services**

The free **Time Zone API** and **Time Conversion API** provide date and time information such as current time, date in various formats, week, month, year, Unix timestamps, UTC/GMT offset and daylight saving time from time zone name, any IPv4 or IPv6 address or geolocation coordinates, IATA code, ICAO code, or UN/LOCODE.

**Get Timezone Info**

It can be consumed with the following input variations:

- For a Time Zone Name
- For any Address (preferably, city address)
- For Location Coordinates (latitude & longitude)
- For any IP address
- For any IATA code
- For any ICAO code
- For any UN/LOCODE
- **Outputs:** time_zone.name, time_zone.current_time, time_zone.date_time_wti and [more time zone fields](https://ipgeolocation.io/documentation/timezone-api.html#reference-to-time-zone-api-response)

![Time zone lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/timezone.png)

**Time Conversion**

Converts a time from one of the following options:

- Convert Time using Time Zone Names
- Convert Time using Location
- Convert Time using Coordinates
- Convert Time using IATA codes
- Convert Time using ICAO codes
- Convert Time using UN/LOCODEs

**Output:** Converted [date/time](https://ipgeolocation.io/documentation/timezone-api.html#reference-to-time-conversion-api-response)

![Time conversion in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/time-conversion.png)

### **Astronomy**

Provides timings for sunrise, sunset, moonrise, moonset, sun azimuth, moon azimuth, sun altitude, moon altitude, sun distance from Earth and moon distance from Earth.

**Get Astronomy Details**

- **Outputs:** astronomy.sunrise, astronomy.sunset, astronomy.moon_phase and [many more.](https://ipgeolocation.io/documentation/astronomy-api.html#reference-to-astronomy-api-response)

![Astronomy lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/astronomy.png)

**Astronomy Time Series Lookup**

- **Outputs:** Daily astronomy data for a defined date range.

![Astronomy date-range lookup in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/astronomy-timeseries.png)

### **User-Agent Parsing**

Provides detailed client system information, allowing for the detection of bots, crawlers, and potential attackers.

**Parse User Agent String**

- **Input:** User agent string
- **Outputs:** provides name, device and [operating system information](https://ipgeolocation.io/documentation/user-agent-api.html#reference-to-user-agent-api-response).

![User agent parsing in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/user-agent.png)

**Parse Bulk User Agent Strings**
- **Input:** Array of User agent strings
- **Outputs:** Collection of parsed user agent objects

![Bulk user agent parsing in Zapier](https://static.ipgeolocation.io/web-assets/images/integrations/zapier/bulk-user-agent.png)

---

## Use Cases

### **Geo‑Targeted Content Blocking**

**Steps:** IP Geolocation, Filters, CMS Tool (WordPress, Webflow)

**Scenario:** Restrict certain content to specific countries.

- **Trigger:** New user visits website.
- **Step 1:** IP Geolocation: Detect user country.
- **Step 2:** Filter: Block or allow access based on country.
- **Step 3:** Action: Show country-specific content or redirect to localized page.

---

### **Real-Time Analytics & Dashboard Enrichment**

**Steps:** IP Geolocation, Google Sheets/Databases, Formatter

**Scenario:** Add location data for website visitors in analytics dashboards.

- **Trigger:** New form submission or event in Google Analytics.
- **Step 1:** IP Geolocation: Capture city, region, and country.
- **Step 2:** Formatter: Standardize location fields.
- **Step 3:** Action: Update Google Sheet or database for reporting with enriched location info.

---

### **Automated Security Alerts for Suspicious Logins**

**Steps:** IP Geolocation, Security Lookup, Slack/Email

**Scenario:** Detect logins from unusual locations and alert security team.

- **Trigger:** User login in an app (Auth0, Firebase, etc.).
- **Step 1:** IP Geolocation: Identify country & city.
- **Step 2:** Security Lookup: Check if IP is from proxy/VPN.
- **Step 3:** Filter: Only alert if location is unusual for that user or risky IP.
- **Action:** Send Slack/Email alert to security team.

---

### **Time-Zone Aware Customer Support Routing**

**Steps:** IP Geolocation, Timezone Info, CRM/Support Tool (Zendesk, Freshdesk)

**Scenario:** Assign tickets to agents in the customer’s local time zone.

- **Trigger:** New support ticket submitted online.
- **Step 1:** IP Geolocation: Identify customer location.
- **Step 2:** Timezone Info: Determine their local time.
- **Step 3:** Action: Assign ticket to agent currently working in that time zone or auto-schedule reply.