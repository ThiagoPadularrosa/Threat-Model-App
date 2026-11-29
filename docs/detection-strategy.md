# Detection Strategies

> Here you can find all the detailed strategies for the risks that can have the most impact and probability to happen In the app where, each one Is explained how it works and the necessary details to be able to detect them.

## Risks

### Risk 1 - Privileged Account Takeover (ATO)

**STRIDE:** Authentication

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

**Detection:** An unusual acumulated count of sessions of administrator account changing the IP address or `User-Agent` being actives, or a lot of login results being administratives success from different locations/devices never seen before in a short interval.

**Possible Alert:** Multiple alerts (specifically more than 2) showing successful admin logins (or active session changes) coming from different locations/devices within 10 minutes.

### Risk 2 - IDOR (Insecure Direct Object Reference)

**STRIDE:** Confidentiality

**Scenario:** User change the `Invoice_id` in the URL or API request to read another user's account `Invoice_id`.

**What things to register in the logs:**

* Timestamp (UTC)
* Authenticated `user_id`
* Action / HTTP Method
* Source IP & `User-Agent`
* Object Owner ID
* Authorization Result/HTTP Status Code (`403 Forbidden` vs `200 OK`)

**Metric:**

`unauthorized_resource_access_attempts_total`

**Detection:** A single User generating multiple Authorization results such as `403 Forbidden` or `200 OK` at the hour of trying to access a resource that it's not available for him or when requesting access to a different object IDs In a short period of time.

**Possible Alert:** More than 5 requests of a single `user_id` trying to access to a different object IDs in a short timeframe (within 2 minutes).

### Risk 3 - Unrestricted Resource Consumption

**STRIDE:** Availability

**Scenario:** A single user or IP address floods a resource-intensive endpoint with excessive requests, degrading system performance

**What things to register In the logs:**

* Timestamp (UTC)
* IP address
* Authenticated `user_id`
* HTTP Responses (`429 Too Many Requests`)
* HTTP Method
* Request & Response Sizes (`Content-Length` headers)

**Metric:**

`http_requests_exceeded_total` or `http_rate_limit_exceeded_total`

**Detection:** A single IP address exceeding the total established rate limit for the http requests `429 Too Many Requests` responses that are triggered by the same `user_id` or like i said an IP address, slowing down the system performance within 1 minute.

**Possible Alert:** More than 95 requests per minute from a single IP address to the same endpoint, or more than 20 `429 Too Many Requests` responses triggered from the same `user_id` or IP within 1 minute.
