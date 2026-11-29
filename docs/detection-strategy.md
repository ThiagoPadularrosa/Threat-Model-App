# Detection Strategies

> Here you can find all the detailed strategies for the risks that can have the most impact and probability to happen in the app; where in each one i cover form the **STRIDE** especification to the alert to trigger when a certain conditions are meet.

## Risks

### Risk 1 - Privileged Account Takeover (ATO)

**STRIDE:** Spoofing (S-Authentication)

**Scenario:** A normal user takes over a privileged account token session or use of credentials obtained through phishing and through a non habitual environment.

**What things to register in the logs:**

* Timestamp (UTC)
* User ID
* Source IP address (a simulated one in this case)
* Hashed Session ID (Session Lifecycle)
* User-Agent (browser/device original vs new)
* Event type

**Metric:**

`admin_session_context_mismatch_total`

**Detection:** Monitor successful administrator authentications and active sessions for unusual changes in `IP addresses`, `User-Agents`, devices, and geographic locations. Relate these indicators with impossible travel, session cookie replay, unexpected MFA device enrollment, and API key creation following suspicious authentication events.

**Possible Alert:** Trigger an alert when more than 2 successful administrator authentications or session changes from previously unseen locations or devices happen within 10 minutes, especially when accompanied by impossible travel or other suspicious post-authentication activities.

### Risk 2 - IDOR (Insecure Direct Object Reference)

**STRIDE:** Information Disclosure(I-Confidentiality)

**Scenario:** A user changes the `Invoice_id` in the URL or API request to read another user's account `Invoice_id`.

**What things to register in the logs:**

* Timestamp (UTC)
* Authenticated `user_id`
* Action / HTTP Method
* Source IP & `User-Agent`
* Object Owner ID
* Authorization Result/HTTP Status Code (`403 Forbidden` vs `200 OK`)

**Metric:**

`unauthorized_resource_access_attempts_total`

**Detection:** Monitor authorization checks including resources that do not belong to the authenticated user. Link the authenticated user ID, resource owner ID, requested resource ID, authorization decision, and HTTP response status. Prioritize successful responses (`200 OK`) when the ownership verification fails, while also monitoring the repeated denied requests (`403 Forbidden`) for possible resource enumeration attempts.

**Possible Alert:** Trigger a high-priority alert when a request returns `200 OK` endpoint failed ownership verification. Besides, trigger an alert when a single user generates more than 5 consecutive denied access attempts including different resource IDs within 2 minutes.

### Risk 3 - Unrestricted Resource Consumption

**STRIDE:** Denial of Service (D-Availability)

**Scenario:** A single user or IP address floods a resource-intensive endpoint with excessive requests, degrading system performance

**What things to register in the logs:**

* Timestamp (UTC)
* IP address
* Authenticated `user_id`
* HTTP Responses (`429 Too Many Requests`)
* HTTP Method
* Request & Response Sizes (`Content-Length` headers)
* Response time
* Resource consumption (CPU and memory usage)
* Request rate within a defined time window
* Rate-limit enforcement result

**Metric:**

`http_requests_exceeded_total` or `http_rate_limit_exceeded_total`

**Detection:** Monitor request rates per IP address and authenticated user, `HTTP 429 Too Many Requests` responses, response times, payload sizes, and resource consumption (CPU and memory). Correlate these indicators to identify excessive requests or resource-intensive operations that may deteriorate the web app performance.

**Possible Alert:** Trigger an alert when a single IP address generates more than 95 requests per minute to the same endpoint, or when a user or IP generates more than 20 `HTTP 429 Too Many Requests` responses within 1 minute. Furthermore, trigger an alert when a high sustained consumption or response time demonstrate potential resource exhaustion.

## Threshold Considerations

The numerical thresholds defined here in this document are illustrative examples for the fictional web application. In a real environment, these values would need to be adjusted and changed according to normal application behavior, traffic patterns, and operational requirements.
