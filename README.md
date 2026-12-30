
# 🌐 Analyzing HTTP Log Files Using Splunk SIEM

![SIEM](https://img.shields.io/badge/Focus-SIEM%20Analysis-blue)
![Splunk](https://img.shields.io/badge/Tool-Splunk%20Enterprise-black)
![Security](https://img.shields.io/badge/Domain-Web%20Security-red)
![Level](https://img.shields.io/badge/Level-Beginner-green)

## 📌 Introduction

Hypertext Transfer Protocol (HTTP) is the foundation of communication between web browsers, applications, and web servers. Every time a user accesses a website, submits a form, or requests a resource, HTTP requests and responses are exchanged.

HTTP access logs provide valuable information about web server activity, including:

- Client IP addresses.
- Requested URLs and endpoints.
- HTTP request methods.
- HTTP response status codes.
- User agents and browser information.
- Request timestamps.
- Referrers and other request metadata.
- Response sizes and processing times, when recorded.

Analyzing HTTP logs using **Splunk SIEM** enables security professionals to monitor web traffic, identify unusual request patterns, investigate suspicious activities, and detect potential web-based security threats.

In this project, we will upload a sample HTTP log dataset into Splunk, inspect its structure, perform searches using Splunk Search Processing Language (SPL), and investigate potentially suspicious web traffic.

> [!NOTE]
> This project focuses on defensive log analysis using historical sample data. Unusual HTTP activity should be treated as an investigation lead, not automatic proof of a security incident.

---

## 🎯 Project Objectives

By completing this project, you will learn how to:

- Understand HTTP access logs and their structure.
- Download and prepare a sample HTTP log dataset.
- Upload HTTP logs into Splunk SIEM.
- Configure indexes and sourcetypes.
- Search and inspect HTTP events using SPL.
- Identify important HTTP log fields.
- Analyze HTTP methods and requested URLs.
- Monitor HTTP response status codes.
- Identify unusual web traffic patterns.
- Investigate suspicious IP addresses and user agents.
- Detect potential web attack indicators.
- Monitor authentication-related web activity when the required fields exist.
- Prepare a basic HTTP security analysis report.

---

## 🧰 Tools and Technologies

| Tool | Purpose |
|---|---|
| **Splunk Enterprise** | Log ingestion, searching, and security analysis |
| **Splunk Search & Reporting** | Running SPL queries and analyzing events |
| **SecRepo HTTP Dataset** | Historical HTTP sample data |
| **Web Browser** | Downloading the sample dataset |
| **VirusTotal** | Optional IP and domain reputation research |
| **MITRE ATT&CK** | Understanding relevant adversary techniques |

---

## 📋 Prerequisites

Before starting, ensure that you have:

- A working Splunk Enterprise instance.
- Access to the Splunk Web interface.
- Basic familiarity with Splunk navigation.
- A sample HTTP log file downloaded to your computer.
- Basic understanding of HTTP requests and response codes.

### Sample HTTP Dataset

For this exercise, use the HTTP log dataset provided by SecRepo.

🔗 **Download HTTP Dataset:** https://www.secrepo.com/maccdc2012/http.log.gz

The dataset is part of the historical MACCDC2012 network traffic collection.

> [!IMPORTANT]
> This is historical sample data, not live web server traffic. Inspect the log format before configuring the Splunk sourcetype and field extractions.

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["Download Sample HTTP Logs"] --> B["Extract and Inspect Log File"]
    B --> C["Open Splunk Web"]
    C --> D["Upload HTTP Dataset"]
    D --> E["Configure Index and Sourcetype"]
    E --> F["Verify Indexed Events"]
    F --> G["Inspect HTTP Log Fields"]
    G --> H["Extract Relevant Fields"]
    H --> I["Analyze HTTP Requests"]
    I --> J["Investigate Response Codes"]
    J --> K["Identify Suspicious Traffic"]
    K --> L["Investigate Potential Web Attacks"]
    L --> M["Prepare Security Report"]
```

---

# 🛠️ Practical Implementation

## Step 1: Download the Sample HTTP Log File

Download the sample HTTP log file from SecRepo:

🔗 https://www.secrepo.com/maccdc2012/http.log.gz

Save the downloaded file in a location accessible from your computer.

The downloaded file uses GZIP compression.

If necessary, extract it using an archive utility such as 7-Zip or an appropriate GZIP utility.

After extraction, open the resulting file using a text editor.

### Understand the HTTP Log Structure

HTTP access logs may contain information such as:

| Field | Description |
|---|---|
| Timestamp | Time when the HTTP event occurred |
| Source IP | IP address of the client |
| Destination IP | IP address of the web server |
| Source Port | Client-side port |
| Destination Port | Web server port |
| Method | HTTP request method |
| URI | Requested resource or endpoint |
| HTTP Version | HTTP protocol version |
| Status | HTTP response status code |
| Response Size | Size of the response |
| User Agent | Browser or application information |
| Referrer | Previous page or referring resource |
| Host | Requested website hostname |

The actual fields depend on the log format.

### Common HTTP Request Methods

| Method | Description |
|---|---|
| GET | Retrieves a resource |
| POST | Submits data to a server |
| PUT | Creates or replaces a resource |
| DELETE | Requests deletion of a resource |
| HEAD | Retrieves response headers without the response body |
| OPTIONS | Requests supported communication options |
| PATCH | Partially modifies a resource |
| CONNECT | Establishes a tunnel, commonly for HTTPS through a proxy |
| TRACE | Requests a diagnostic loopback response |

### Common HTTP Response Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found / Temporary Redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

## Step 2: Upload HTTP Logs to Splunk

1. Open your Splunk Web interface.
2. Log in using your Splunk credentials.
3. Navigate to **Add Data**.
4. Select **Upload**.
5. Click **Select File**.
6. Browse to the extracted HTTP log file.
7. Select the file and proceed.

Splunk provides an upload workflow for ingesting local log files.

---

## Step 3: Configure the Source Type and Index

After selecting the file, review the data preview and input settings.

For this exercise, use the following example configuration:

| Setting | Example | Description |
|---|---|---|
| Host | `web-lab` | Identifies the logical source host |
| Source Type | `maccdc_http` | Custom label for this HTTP dataset |
| Index | `http_lab` | Dedicated index for HTTP analysis |

These are example names. Use the same values consistently in your SPL searches.

### Review the Log Format

Before submitting the file, check:

- Are events separated by individual lines?
- Does the file contain a `#fields` header?
- Are fields separated by tabs or spaces?
- Are timestamps recognized correctly?
- Are HTTP requests and responses represented in the same event?
- Are URLs and user-agent values preserved correctly?

The MACCDC2012 HTTP dataset may use Zeek/Bro-style HTTP records. If so, inspect its `#fields` header and configure field extraction according to the actual field order and delimiters.

Do not assume that selecting `access_combined` automatically extracts fields from a Zeek/Bro-style log.

After reviewing the settings:

1. Confirm event-breaking configuration.
2. Verify timestamp recognition.
3. Select the intended index.
4. Review the sourcetype.
5. Click **Submit**.

---

## Step 4: Verify the HTTP Log Upload

After uploading the dataset, navigate to **Search & Reporting**.

Run the following search:

```spl
index=http_lab sourcetype=maccdc_http
```

To display the first 20 events:

```spl
index=http_lab sourcetype=maccdc_http
| head 20
```

To calculate the total number of indexed HTTP events:

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS total_http_events
```

### What to verify

- Events are successfully indexed.
- Individual HTTP records are displayed correctly.
- Timestamps are recognized.
- Raw event data is readable.
- The selected index and sourcetype are correct.

> [!WARNING]
> If no events appear, verify the index, sourcetype, time range, and upload status. Incorrect event-breaking or timestamp settings can also affect search results.

---

# 🔍 HTTP Log Analysis Using SPL

The following searches assume that the relevant HTTP fields have been extracted successfully.

The examples use common Zeek/Bro-style field names:

| Field | Meaning |
|---|---|
| `id.orig_h` | Client IP address |
| `id.resp_h` | Web server IP address |
| `method` | HTTP request method |
| `host` | Requested hostname |
| `uri` | Requested URI |
| `status_code` | HTTP response status |
| `user_agent` | Client user-agent information |
| `referrer` | Referring URL |
| `request_body_len` | Recorded request body length |
| `response_body_len` | Recorded response body length |

Your dataset may use different field names. Confirm the actual fields before running the searches.

## Step 5: Inspect Available HTTP Fields

Start by examining a sample of indexed events.

```spl
index=http_lab sourcetype=maccdc_http
| head 20
```

Review the extracted fields and raw event content.

To identify available fields:

```spl
index=http_lab sourcetype=maccdc_http
| fieldsummary
```

If the fields are not extracted automatically, configure field extraction based on the actual log structure.

### Example: Extract Fields Using rex

The following example demonstrates how to extract a request method and URI from a raw event containing an HTTP request line:

```spl
index=http_lab sourcetype=maccdc_http
| rex field=_raw "(?<http_method>GET|POST|PUT|DELETE|HEAD|OPTIONS|PATCH)\s+(?<http_uri>\S+)\s+HTTP/"
| table _time http_method http_uri _raw
```

This is an illustrative example. It assumes that the raw event contains an HTTP request line.

For Zeek/Bro-style tab-separated logs, use the `#fields` header and actual field order to configure extraction rather than relying on this request-line expression.

---

## Step 6: Search for HTTP Events

Retrieve all events from the uploaded HTTP dataset.

```spl
index=http_lab sourcetype=maccdc_http
```

To display selected fields:

```spl
index=http_lab sourcetype=maccdc_http
| table _time id.orig_h id.resp_h method host uri status_code user_agent
```

### What to investigate

- Which clients are communicating with web servers?
- Which websites and endpoints are being requested?
- What HTTP methods are being used?
- Which response codes are being returned?
- Are there repeated requests from unfamiliar clients?
- Are there unusual user-agent values?

---

## Step 7: Analyze HTTP Request Methods

Identify the most frequently used HTTP methods.

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS request_count BY method
| sort - request_count
```

### Security relevance

Investigate:

- Unexpected PUT or DELETE requests.
- Unusual use of TRACE or CONNECT.
- Large volumes of POST requests.
- Request methods that are not normally used by the application.

An unusual HTTP method is not automatically malicious. Consider the web application's normal functionality before classifying it as suspicious.

---

## Step 8: Identify the Most Frequently Requested URLs

Find the most frequently requested URIs.

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS request_count BY uri
| sort - request_count
| head 20
```

Alternatively, use the `top` command:

```spl
index=http_lab sourcetype=maccdc_http
| top limit=10 uri
```

### Security relevance

Look for:

- Unexpected administrative endpoints.
- Repeated requests to sensitive resources.
- Requests for unusual file paths.
- Repeated access to nonexistent resources.
- Unusual access to application configuration or backup files.

---

## Step 9: Analyze HTTP Response Status Codes

Analyze the distribution of HTTP response codes.

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| stats count AS response_count BY status_num
| sort status_num
```

### Investigate HTTP Error Responses

Identify HTTP responses with status codes of 400 or higher.

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| where status_num >= 400
| stats count AS error_count BY status_num
| sort - error_count
```

### Security relevance

Investigate:

- Repeated 401 responses.
- Repeated 403 responses.
- Large volumes of 404 responses.
- Unexpected 500-series errors.
- Sudden increases in 429 responses.

Possible explanations include:

- Incorrect URLs or broken links.
- Authentication failures.
- Unauthorized resource access attempts.
- Automated scanning.
- Application errors.
- Rate limiting.

Response codes should be interpreted with the request context and application behavior.

---

## Step 10: Identify the Most Active Client IP Addresses

Determine which clients generate the highest number of HTTP requests.

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS total_requests BY id.orig_h
| sort - total_requests
| head 20
```

### Security relevance

Look for:

- Clients generating unusually high request volumes.
- Unknown IP addresses accessing the web server.
- Repeated requests from a single client.
- Unexpected activity from internal systems.
- Clients generating large numbers of error responses.

A high request count does not necessarily indicate an attack. Legitimate applications, crawlers, and automated monitoring systems can also generate significant traffic.

---

## Step 11: Analyze HTTP Traffic Over Time

Analyze HTTP request volume in one-hour intervals.

```spl
index=http_lab sourcetype=maccdc_http
| timechart span=1h count AS http_requests
```

### Investigate Traffic Spikes

Look for:

- Sudden increases in HTTP request volume.
- Unusual traffic outside normal operating hours.
- Repeated bursts of requests.
- Unexpected changes in traffic patterns.

To analyze HTTP error activity over time:

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| where status_num >= 400
| timechart span=1h count AS http_errors
```

> [!TIP]
> Compare traffic volume against a normal baseline. A spike may be caused by legitimate business activity, software updates, monitoring systems, or automated crawlers.

---

## Step 12: Investigate Repeated HTTP Error Responses

Identify clients generating large numbers of HTTP errors.

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| where status_num >= 400
| stats count AS error_count BY id.orig_h status_num
| sort - error_count
| head 20
```

### Security relevance

Repeated HTTP errors from one client may indicate:

- Automated endpoint discovery.
- Incorrect application configuration.
- Repeated unauthorized access attempts.
- Vulnerability scanning.
- Broken application requests.

Investigate the requested URI, user agent, and timing before deciding whether the activity is suspicious.

---

## Step 13: Analyze User-Agent Information

The User-Agent header provides information about the client application or browser.

Identify the most frequently observed user agents:

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS request_count BY user_agent
| sort - request_count
| head 20
```

### Security relevance

Investigate:

- Unexpected or unfamiliar user agents.
- Empty or missing user-agent values.
- Unusual automated client identifiers.
- Large request volumes from one user agent.

> [!NOTE]
> User-Agent values are supplied by clients and can be modified or spoofed. They should not be treated as reliable proof of a particular browser, operating system, or application.

---

## Step 14: Investigate Suspicious HTTP Request Patterns

Web applications may receive unusual requests containing suspicious characters, unexpected parameters, or potentially malicious input.

Search for common suspicious patterns in requested URIs.

```spl
index=http_lab sourcetype=maccdc_http
| where match(uri, "(?i)(\\.\\./|%2e%2e|union.*select|<script|etc/passwd)")
| table _time id.orig_h host uri method status_code
```

### What this search looks for

| Pattern | Potential Relevance |
|---|---|
| `../` | Possible directory traversal attempt |
| `%2e%2e` | URL-encoded traversal pattern |
| `union.*select` | Possible SQL injection indicator |
| `<script` | Possible cross-site scripting indicator |
| `etc/passwd` | Possible attempt to access a sensitive system file |

> [!WARNING]
> These are simple pattern-matching examples, not complete attack detectors. Legitimate requests can contain similar strings, and malicious payloads can use encoding or alternative syntax to evade basic searches. Validate suspicious events using application logs and other available evidence.

---

## Step 15: Investigate HTTP Authentication Failures

If your HTTP logs contain authentication-related fields, investigate failed login attempts.

For example, if the dataset includes an `action` field and a `user` field:

```spl
index=http_lab sourcetype=maccdc_http action=login status=failed
| stats count AS failed_attempts BY user
| sort - failed_attempts
```

If the logs instead contain HTTP status codes, investigate repeated 401 responses:

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| where status_num=401
| stats count AS authentication_errors BY id.orig_h
| sort - authentication_errors
```

### Security relevance

Look for:

- Repeated authentication failures.
- Multiple failed login requests from one client.
- Unusual login activity.
- Repeated access to protected resources.
- Failed authentication followed by successful access.

> [!NOTE]
> HTTP access logs do not always contain usernames or explicit login results. Application authentication logs may be required for reliable user-level investigation.

---

## Step 16: Analyze HTTP Response Sizes

If the dataset includes a numeric response-size field, analyze the recorded response sizes.

```spl
index=http_lab sourcetype=maccdc_http
| eval response_bytes=tonumber(response_body_len)
| where isnotnull(response_bytes)
| stats count AS response_events sum(response_bytes) AS total_bytes avg(response_bytes) AS average_bytes BY id.resp_h
| sort - total_bytes
```

### Security relevance

Investigate:

- Unusually large responses.
- Unexpected data downloads.
- Large response volumes from sensitive endpoints.
- Significant changes in response sizes.

> [!IMPORTANT]
> Confirm whether the field represents response body bytes, total response bytes, or another measurement. Do not interpret it as complete network transfer volume without understanding the source log format.

---

## Step 17: Identify Potentially Sensitive URL Access

Search for requests involving common administrative or sensitive endpoint names.

```spl
index=http_lab sourcetype=maccdc_http
| where match(uri, "(?i)(admin|login|backup|config|\\.env|phpmyadmin)")
| table _time id.orig_h host method uri status_code
```

### Security relevance

Investigate:

- Repeated access attempts to administrative pages.
- Requests for configuration or backup files.
- Unexpected access to login endpoints.
- Attempts to access management interfaces from unfamiliar clients.

These endpoint names are examples only. An application may legitimately use some of them.

---

# 📊 Additional HTTP Investigation Queries

The following searches provide additional SPL practice.

## 1. Find the Top HTTP Hosts

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS request_count BY host
| sort - request_count
| head 20
```

## 2. Find the Most Common HTTP Methods by Client

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS request_count BY id.orig_h method
| sort - request_count
```

## 3. Find Clients Generating Multiple 404 Responses

```spl
index=http_lab sourcetype=maccdc_http
| eval status_num=tonumber(status_code)
| where status_num=404
| stats count AS not_found_requests BY id.orig_h
| where not_found_requests > 10
| sort - not_found_requests
```

## 4. Identify Clients Making Requests to Multiple Unique URLs

```spl
index=http_lab sourcetype=maccdc_http
| stats count AS total_requests dc(uri) AS unique_uris BY id.orig_h
| sort - unique_uris
| head 20
```

## 5. Identify HTTP Requests Using POST

```spl
index=http_lab sourcetype=maccdc_http method=POST
| table _time id.orig_h host uri status_code user_agent
```

## 6. Find Requests with Unusual HTTP Methods

```spl
index=http_lab sourcetype=maccdc_http
| where NOT in(method, "GET", "POST", "HEAD", "OPTIONS")
| stats count AS request_count BY method id.orig_h
| sort - request_count
```

## 7. Review HTTP Activity for a Specific Client

Replace the example IP address with an address observed in your dataset.

```spl
index=http_lab sourcetype=maccdc_http id.orig_h="192.168.1.10"
| table _time host method uri status_code user_agent
```

> [!NOTE]
> These searches assume the listed fields are available and correctly extracted. Replace field names where the actual dataset uses a different schema.

---

# 🧪 Practical Exercises

Complete the following exercises to reinforce your understanding.

| Exercise | Task | Expected Learning Outcome |
|---|---|---|
| 1 | Download and upload the HTTP dataset | Understand log ingestion |
| 2 | Verify indexed events | Confirm data availability |
| 3 | Inspect available HTTP fields | Understand log structure |
| 4 | Analyze HTTP request methods | Understand web traffic patterns |
| 5 | Identify the most requested URLs | Find frequently accessed resources |
| 6 | Analyze HTTP response codes | Investigate application responses |
| 7 | Identify active client IPs | Understand client activity |
| 8 | Analyze user-agent information | Identify client application patterns |
| 9 | Investigate repeated HTTP errors | Identify unusual requests |
| 10 | Search for suspicious URI patterns | Practice web attack investigation |
| 11 | Investigate authentication failures | Monitor login-related activity |
| 12 | Analyze response sizes | Understand recorded response volumes |
| 13 | Prepare an HTTP security report | Document investigation findings |

---

# 📝 HTTP Security Analysis Report Template

After completing the exercises, document your observations.

## 1. Project Information

| Item | Details |
|---|---|
| Project | HTTP Log Analysis Using Splunk SIEM |
| Dataset | MACCDC2012 HTTP Logs |
| SIEM Platform | Splunk Enterprise |
| Analysis Type | HTTP Traffic and Web Security Analysis |
| Analyst | [Your Name] |
| Analysis Date | [Date] |

## 2. Analysis Summary

Describe the HTTP dataset, the analysis performed, and the overall observations.

## 3. Key Findings

| Investigation Area | Observation | Status |
|---|---|---|
| HTTP Clients | [Document observations] | [Normal / Investigate] |
| HTTP Methods | [Document observations] | [Normal / Investigate] |
| Requested URLs | [Document observations] | [Normal / Investigate] |
| Response Codes | [Document observations] | [Normal / Investigate] |
| User Agents | [Document observations] | [Normal / Investigate] |
| Authentication Activity | [Document observations] | [Normal / Investigate] |
| Traffic Spikes | [Document observations] | [Normal / Investigate] |
| Suspicious URI Patterns | [Document observations] | [Unverified / Investigate] |

## 4. Evidence Collection

Include relevant evidence such as:

- Splunk search queries.
- Screenshots of HTTP event searches.
- HTTP method statistics.
- Top requested URLs.
- HTTP response-code statistics.
- Client IP activity.
- User-agent analysis.
- Suspicious URI search results.
- Traffic-over-time charts.

## 5. Conclusion

Summarize the results of the HTTP log analysis.

Clearly distinguish between:

- Normal web traffic.
- Unusual but unconfirmed activity.
- Confirmed security incidents, if supported by sufficient evidence.

---

# 🔐 Security Best Practices

When monitoring HTTP activity:

- Prefer HTTPS over unencrypted HTTP for sensitive communications.
- Use secure TLS configurations.
- Monitor repeated authentication failures.
- Investigate unusual request methods and URI patterns.
- Monitor unexpected access to administrative endpoints.
- Protect web server logs from unauthorized access or modification.
- Restrict access to Splunk indexes containing sensitive information.
- Avoid logging passwords, session tokens, and other sensitive request data.
- Use appropriate log retention policies.
- Correlate HTTP activity with firewall, DNS, endpoint, and application logs.
- Validate suspicious events before declaring a security incident.
- Maintain regular monitoring and review of web traffic patterns.

---

# ⚠️ Common Challenges and Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No HTTP events returned | Incorrect index or sourcetype | Verify upload settings |
| Events appear as one record | Incorrect event-breaking configuration | Review line-breaking settings |
| Missing HTTP fields | Field extraction not configured | Inspect raw events and configure extraction |
| Incorrect timestamps | Timestamp parsing issue | Review timestamp recognition |
| Missing user-agent values | Field unavailable or extraction issue | Inspect actual log format |
| Status code comparisons fail | Status field is not numeric | Convert with `tonumber()` |
| Suspicious URI search returns no results | Different encoding or field name | Inspect raw events and extraction |
| Login searches return no results | Authentication fields are not present | Review application authentication logs |

---

# 📚 Key Concepts Learned

After completing this project, you should understand:

- The purpose of HTTP logs in web security monitoring.
- How to ingest HTTP logs into Splunk SIEM.
- The importance of indexes and sourcetypes.
- How to inspect raw HTTP events and extracted fields.
- How to use SPL commands such as `stats`, `sort`, `top`, `rex`, `eval`, `where`, and `timechart`.
- How to analyze HTTP methods and requested URLs.
- How to investigate HTTP response codes.
- How to identify unusual client and user-agent activity.
- How to investigate potential web attack indicators.
- How to document HTTP security findings.

---

# 🔗 Official Documentation and References

| Resource | Description |
|---|---|
| [Splunk Documentation](https://help.splunk.com/) | Official Splunk product documentation |
| [Splunk Upload Data](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.0/how-to-get-data-into-your-splunk-deployment/upload-data) | Uploading files into Splunk |
| [Splunk rex Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex) | Extracting fields using regular expressions |
| [Splunk stats Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/stats) | Aggregating search results |
| [Splunk timechart Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/timechart) | Analyzing activity over time |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Understanding common web application security risks |
| [MITRE ATT&CK](https://attack.mitre.org/) | Understanding adversary tactics and techniques |
| [SecRepo](https://www.secrepo.com/) | Security data sample repository |
| [Zeek Documentation](https://docs.zeek.org/) | Understanding Zeek network protocol logs |
| [VirusTotal](https://www.virustotal.com/) | IP and domain reputation research |

---

## 🏁 Conclusion

HTTP log analysis is an important part of web security monitoring because it provides visibility into client requests, server responses, application endpoints, and web traffic patterns.

Using Splunk SIEM, security analysts can transform raw HTTP logs into searchable events, identify unusual request behavior, investigate repeated errors, and detect potential web attack indicators.

This project provides practical experience with log ingestion, field extraction, SPL searches, HTTP traffic analysis, anomaly investigation, and security reporting.

**Keep practicing, investigate carefully, and always validate your findings with supporting evidence.** 🔐
