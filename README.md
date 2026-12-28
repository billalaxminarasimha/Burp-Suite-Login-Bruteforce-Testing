# Burp-Suite-Login-Bruteforce-Testing
Testing a login form's input fields using Burp Suite Intruder with a wordlist-based attack on a deliberately vulnerable demo site (Altoro Mutual).

## Overview
This project demonstrates testing the username and password input fields of a web application's login form using **Burp Suite**. The goal was to check how the login form handles repeated, automated login attempts and whether weak or guessable credentials could be identified using a wordlist-based attack.

The target used is **Altoro Mutual**, a deliberately vulnerable demo banking site built by IBM/HCL specifically for security testing practice. No real systems, data, or users were involved.

**Target:** `https://demo.testfire.net`
**Tool used:** Burp Suite (Community Edition)
**Attack type:** Intruder — Cluster Bomb attack (username + password fields tested together)

## Objective
To test the login form's input fields against a wordlist of common usernames and passwords, and determine whether any valid credential combination exists that an attacker could easily guess.

## Methodology

1. **Reconnaissance** — Opened the Altoro Mutual login page to identify the username and password input fields.
2. **Intercept the request** — Used Burp Proxy to capture the login POST request and confirm the exact parameter names (`uid` and `passw`).
3. **Configure Intruder** — Set both `uid` and `passw` as payload positions and selected a Cluster Bomb attack, so every username is tested against every password in the list.
4. **Load wordlists** — Loaded a list of common usernames and a list of common passwords (100+ entries) into the two payload sets.
5. **Run the attack** — Started the attack and monitored the responses.
6. **Analyze results** — Sorted results by response length and status code to spot the request that behaved differently from the rest (a sign of a successful login).
7. **Verify manually** — Took the credential pair that stood out and logged into the site directly through a browser to confirm it worked.

## Findings

A successful login was found using:

| Username | Password  |
|----------|-----------|
| jsmith   | demo1234  |

This request returned a `302 Found` response redirecting to `/bank/main.jsp`, unlike all other attempts which returned a consistent `126`-byte response. Manually testing these credentials on the live login page confirmed access to the account ("Hello John Smith").

## Screenshots

### 1. Login Page
![Login Page](Login%20Page.png)
*The Altoro Mutual login form before the attack*

### 2. Intercepted Login Request
![Intercepted Login Request](Intercepted%20Login%20Request.png)
*Burp Proxy capturing the login POST request*

### 3. Intruder Attack Setup
![Intruder Attack Setup](Intruder%20Attack%20Setup.png)
*Cluster bomb attack with both fields set as payload positions*

### 4. Attack Results
![Attack Results](Attack%20Results.png)
*Successful attempt standing out by response length*

### 5. Successful Login Response
![Successful Login Response](Successful%20Login%20Response.png)
*Raw 302 redirect response*

### 6. Logged In Account Page
![Logged In Account Page](Logged%20In%20Account%20Page.png)
*Manual login confirming the credentials work*
## Why This Matters
This test shows how a login form without protections like account lockout, CAPTCHA, or rate limiting can be vulnerable to automated credential-guessing attacks. Real-world applications should implement:

- Account lockout after a set number of failed attempts
- CAPTCHA on repeated failed logins
- Rate limiting / throttling on login requests
- Strong password policies to reduce the chance of common passwords being valid

## Disclaimer
This testing was performed only against `testfire.net`, a public site intentionally built for security practice and authorized testing. This project is for educational purposes only and should never be used against systems you do not have explicit permission to test.
