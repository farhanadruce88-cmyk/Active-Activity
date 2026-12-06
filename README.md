# LAB 4: Active Footprinting & Web Vulnerability Assessment (Individual)

* **Name:** Mohamad Farhan Adruce bin Mohamad Muzaffar
* **Class:** L01=B01

---

## 1. Target Setup (Victim)
* **Target Application:** OWASP Juice Shop (Intentionally Vulnerable Web Application)
* **Target URL:** `https://juice-shop.herokuapp.com/#/`
* **Hosting & Service:** Hosted cloud web application accessible over HTTPS (Port 443)
* **Assessment Scope:** Strictly limited to the web application layer (HTTP/HTTPS on Port 80/443), adhering to lab constraints (*"Attack only web"*). No host-level port scanning, denial-of-service, or infrastructure-level attacks were performed.

---

## 2. Own Host Setup (Attacker)
* **Operating System:** Windows 10/11 (`Version 10.0.26300.9974`)
* **Tools Used:** Web Browser with Built-in Developer Tools (`Network` and `Sources` panels) and Windows Command Prompt (`cmd.exe`) with `curl.exe`.

---

## 3. Active Footprinting Activities & Findings

### Activity 1: HTTP Response Header & Server Fingerprinting
* **Method / Command Executed:** `curl.exe -I https://juice-shop.herokuapp.com/`
* **Explanation:** Sent an HTTP `HEAD` request directly to the root web endpoint to inspect server banners, hosting infrastructure headers, caching rules, and browser security headers.
* **Findings:** Sent an HTTP `HEAD` request directly to the root web endpoint and observed `Server: Heroku` and `Via: 1.1 heroku-router` (confirming Heroku routing), `Access-Control-Allow-Origin: *` (permissive cross-origin policy), `X-Content-Type-Options: nosniff` and `X-Frame-Options: SAMEORIGIN` (partial hardening headers with no strict `Content-Security-Policy`), and `X-Recruiting: /#/jobs` (a custom header leaking an internal route path).
* **Evidence:** ![HTTP Header Fingerprinting](images/activity1-curl-headers.png)

### Activity 2: Header-Disclosed Route Verification (`/#/jobs`)
* **Method / Target Checked:** Navigated directly to `https://juice-shop.herokuapp.com/#/jobs` after observing `X-Recruiting: /#/jobs` in the HTTP response headers.
* **Explanation:** Followed up on a custom response header lead to verify whether the referenced application route resolves and renders on the frontend.
* **Findings:** Confirmed that informational HTTP response headers can expose internal or unlinked frontend routes within the single-page application.
* **Evidence:** ![Header-Disclosed Route Verification](images/activity2-jobs-route.png)

### Activity 3: Client-Side JavaScript Bundle & Route Enumeration (`/#/score-board`)
* **Method / Tool Used:** Browser Developer Tools -> **Sources** tab -> `main.js`
* **Explanation:** Inspected client-side JavaScript bundles delivered to the browser and searched `main.js` for route definitions (`routerLink`) to uncover unlinked or hidden frontend paths.
* **Findings:** Searching `main.js` for `score-board` returned 7 matches including `'/score-board'` inside an Angular `routerLink` array, and navigating directly to `https://juice-shop.herokuapp.com/#/score-board` loaded the hidden Score Board page without a visible navigation link, showing Broken Access Control / Security Through Obscurity.
* **Evidence:**
  ![JS Route Discovery in main.js](images/activity3-sources-scoreboard.png)
  ![Direct Access to Score Board](images/activity3-scoreboard-page.png)

### Activity 4: REST API & Authentication Traffic Mapping
* **Method / Tool Used:** Browser Developer Tools -> **Network** tab (`Fetch/XHR` filter with `Keep log` enabled)
* **Explanation:** Monitored live `Fetch/XHR` requests generated during login and page transitions to identify backend REST API endpoints, HTTP methods, and response status codes.
* **Findings:** Mapped backend endpoints including `POST /rest/user/login`, `GET /rest/user/whoami`, `GET /rest/user/whoami?fields=email`, `POST /rest/saveLoginIp`, and `GET /rest/products/search?q=`, observing HTTP `200` responses during session initialization and authentication flows.
* **Evidence:** ![Network API Traffic](images/activity4-network-api.png)

### Activity 5: Authentication Endpoint Input Probing & Search Reflection
* **Method / Payload Tested:** Submitted `' OR '1'='1'--` in the `email` parameter (with arbitrary password input) to `POST /rest/user/login`, and tested `<iframe src="javascript:alert('XSS')">` in the product search bar (`/#/search?q=`).
* **Explanation:** Actively probed how the application handles SQL metacharacters (`'` and `--`) in authentication input and how search query parameters are rendered in the DOM.
* **Findings:** The login endpoint returned HTTP `200` followed by authenticated `whoami` requests without a valid password (SQL Injection authentication bypass), while the search bar reflected the injected `iframe` payload into the DOM and executed JavaScript (`juice-shop.herokuapp.com says xss`, DOM-Based Cross-Site Scripting).
* **Evidence:**
  ![SQLi Login Bypass](images/activity5-sqli-login.png)
  ![DOM XSS Proof](images/activity5-dom-xss.png)

---

## 4. Limitations (Interpretation & Analysis)
* **Web-Only Scope Boundary:** Per lab rules (*"Attack only web"*), testing was strictly confined to HTTP/HTTPS traffic on Port 443, avoiding host-level reconnaissance (such as `nmap` port scans or OS fingerprinting) and heavy automated brute-forcing tools to respect scope and shared infrastructure.
* **Shared Public Sandbox Instability:** Because `juice-shop.herokuapp.com` is a shared hosted instance on Heroku, dyno spin-up/latency and background API calls can cause slow loading spinners (such as on `/#/score-board`), and shared application state can be affected by other users or periodic resets.
* **Client-Side Framework Filtering:** Angular's built-in DOM sanitization blocks basic `<script>` tags in search inputs, requiring an alternative HTML vector (`<iframe src="javascript:...">`) to confirm script execution.
* **Overall Security Interpretation:** Combining active footprinting across HTTP headers, client-side JavaScript bundles, and API inputs illustrates how exposed routes (`X-Recruiting` and `main.js`) paired with missing input validation (SQLi and DOM XSS) create severe web application risk.
