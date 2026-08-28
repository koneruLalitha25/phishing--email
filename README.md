## phishing--email

## Objective

To analyze a sample email and identify potential phishing indicators by examining the sender address, email headers, authentication information, URLs, attachments, language, and other suspicious characteristics.

## Tools Used

* Email Header Analyzer
* Gmail
* Browser
* URL analysis tools
* Text Editor

## Sample Email Details

| Field          | Details                                                                |
| -------------- | ---------------------------------------------------------------------- |
| **From**       | koneru lalitha sree `<hejalane2125@gmail.com>`                         |
| **To**         | `nedih45156@robustq.com`                                               |
| **Date**       | Fri, 28 Aug 2026 15:59:36 +0530                                        |
| **Subject**    | Blank                                                                  |
| **Total Hops** | 2                                                                      |
| **Message-ID** | `<CAC8OnJOkzTNR18WsxpBK9vY_qgY1Zz5hAsiXVvcoKh99XF7bSg@mail.gmail.com>` |

---

## 1. Sender Email Analysis

The sender address was examined for possible spoofing.

**Sender:**

`hejalane2125@gmail.com`

The email uses a Gmail address, and the headers show that the message passed through Google's mail infrastructure:

`mail-ed1-f46.google.com`

The `Message-ID` also ends with:

`@mail.gmail.com`

No obvious mismatch between the displayed sender address and the observed Google mail infrastructure was identified.

**Finding:** No obvious sender spoofing was identified from the available header information. However, this does not by itself prove that the sender is trustworthy.

---

## 2. Email Header Analysis

The email header was analyzed using an online email header analyzer.

### Message Route

The message contained two recorded hops:

**Hop 1:**

`mail-ed1-f46.google.com`

**Hop 2:**

`7bd1af24aee2 (Haraka/3.2.1)`

Both hops were recorded at approximately:

`28 Aug 2026 10:29:46 GMT`

The observed IP address was:

`10.244.13.189`

This is a private IP address and does not identify the sender's public Internet address.

### Header Findings

| Header              | Observation                                      |
| ------------------- | ------------------------------------------------ |
| From                | `hejalane2125@gmail.com`                         |
| To                  | `nedih45156@robustq.com`                         |
| Message-ID          | Ends with `@mail.gmail.com`                      |
| Sending Server      | `mail-ed1-f46.google.com`                        |
| Intermediate Server | `Haraka/3.2.1`                                   |
| Observed IP         | `10.244.13.189`                                  |
| Subject             | Blank                                            |
| DKIM Signature      | Present                                          |
| DKIM Domain         | `gmail.com`                                      |
| DKIM Selector       | `20251104`                                       |
| SPF Result          | Not available in supplied authentication results |
| DMARC Result        | Not available in supplied authentication results |

### Authentication Analysis

The raw header contains a `DKIM-Signature`:

`d=gmail.com`

and:

`s=20251104`

Therefore, a DKIM signature **is present**.

However, the supplied header does not contain a `DKIM=pass` result. Therefore, the presence of the signature alone should not be interpreted as proof that DKIM verification succeeded.

**Finding:** DKIM signature present, but verification result could not be confirmed. SPF and DMARC results were not available in the supplied headers.

---

## 3. Suspicious Links or Attachments

The analyzed email contains the following URL:

`https://ksbakers.com/`

The URL should be investigated separately before opening it.

### URL Investigation

The domain does not correspond to the Gmail sender domain:

* Sender domain: `gmail.com`
* URL domain: `ksbakers.com`

This domain mismatch is a **potential phishing indicator**, although it does not automatically mean that the URL is malicious. A legitimate email can contain links to third-party websites.

**Finding:** An external URL was identified and requires further investigation.

### Attachments

No suspicious attachment was identified in the supplied header information.

---

## 4. Urgent or Threatening Language

The available email content should be examined for common social-engineering indicators such as:

* Urgent requests
* Threats of account suspension
* Requests to verify an account
* Requests for passwords or OTPs
* Financial demands
* "Act immediately" messages

No such language was identified from the email content provided for this analysis.

**Finding:** No obvious urgent or threatening language was identified.

---

## 5. URL Mismatch Analysis

The sender is:

`hejalane2125@gmail.com`

The email contains a link to:

`https://ksbakers.com/`

The sender and link use different domains.

This is worth investigating because phishing emails frequently use external domains to redirect victims to fake login pages or malicious websites.

**Finding:** Domain mismatch identified between the sender and the URL.

> Note: A domain mismatch alone does not prove phishing. The actual destination and website reputation should be checked using safe URL-analysis methods.

---

## 6. Spelling and Grammar Analysis

The email body should be reviewed for:

* Spelling mistakes
* Poor grammar
* Unusual wording
* Inconsistent formatting
* Excessive capitalization
* Unprofessional language

Based on the available content, no significant spelling or grammar errors were identified.

**Finding:** No major grammatical or spelling indicators were observed.

---

## 7. Phishing Indicators Summary

| Phishing Indicator         | Status            | Observation                                            |
| -------------------------- | ----------------- | ------------------------------------------------------ |
| Suspicious sender          | ⚠️ Possible       | Sender uses Gmail; trustworthiness cannot be confirmed |
| Sender spoofing            | ❌ Not confirmed   | No obvious mismatch in supplied headers                |
| DKIM signature             | ✅ Present         | `d=gmail.com`, selector `20251104`                     |
| DKIM verification          | ⚠️ Unconfirmed    | No `DKIM=pass` result available                        |
| SPF                        | ⚠️ Not available  | No SPF result in supplied authentication data          |
| DMARC                      | ⚠️ Not available  | No DMARC result in supplied authentication data        |
| External URL               | ⚠️ Present        | `https://ksbakers.com/`                                |
| Sender/URL domain mismatch | ⚠️ Yes            | Gmail sender vs. `ksbakers.com`                        |
| Suspicious attachment      | ❌ Not identified  | No attachment found                                    |
| Urgent language            | ❌ Not identified  | No obvious urgency                                     |
| Threatening language       | ❌ Not identified  | No threats                                             |
| Spelling/grammar errors    | ❌ Not significant | No major errors observed                               |
| Blank subject              | ⚠️ Yes            | Subject field is empty                                 |

---

## 8. Overall Risk Assessment

### Risk Level: **Potentially Suspicious — Requires Further Investigation**

The email contains some characteristics that warrant investigation, particularly the presence of an external URL (`ksbakers.com`) that does not match the sender's Gmail domain and the absence of SPF/DMARC authentication results in the supplied headers.

At the same time, there is no evidence in the supplied information of a malicious attachment, threatening language, or credential-stealing request. The raw header also contains a DKIM signature associated with `gmail.com`.

Therefore, the available evidence is **not sufficient to conclusively classify the email as phishing**.

---

## Conclusion

The email was examined using sender analysis, header analysis, authentication review, URL inspection, and social-engineering indicators. The main suspicious characteristic identified was the external URL `https://ksbakers.com/`, which uses a different domain from the Gmail sender address. A DKIM signature was present, but successful DKIM verification could not be confirmed, while SPF and DMARC results were not available in the supplied headers. Based on the available evidence, the email should be treated as **potentially suspicious and investigated further rather than immediately classified as malicious**.

## Skills Demonstrated

* Phishing Email Analysis
* Email Header Analysis
* Sender Spoofing Detection
* SPF, DKIM and DMARC Concepts
* URL Analysis
* Social Engineering Detection
* Threat Identification
* Basic Digital Forensics
* Security Documentation
