# Getting access

Part of the ePost API documentation. Canonical page: https://developer.klara.ch/epost-preview/#access

## Getting access

### Test environment

Self-service, no approval needed. The API lives on `https://api-test.klara-epost.tech`, the web interface on `test.klara-epost.tech`.

1. Open `test.klara-epost.tech` in a desktop browser and register. **The email address and password you set here are the credentials you will use in the API token flow.** You may use different ones on production.

2. Register as a business tenant, accept the terms and enter your company details.

3. Open the widgets and activate **eLetter: Versand**, free of charge.

> **Warning: Which endpoints you may call depends on what you activated**
>
> This is the most common reason for an unexpected `403`. The **eLetter: Versand** subscription on the test environment, **ePost SmartSend** on production, unlocks Sending, Preview Services, Monitoring and Standard Identity Matching. The **Digital Letterbox** has to be activated separately and unlocks the letterbox endpoints.

#### Receiving as well as sending

If you also want to receive, activate the digital letterbox on the same tenant or register a second one. Either way you get a company tenant. The step that surprises people: you have to verify the company with a code, and **on test no letter is ever posted**. The code comes by email from enterprise support, so ask for it in writing.

**Send this email** to [support.enterprise@epostservice.ch](mailto:support.enterprise@epostservice.ch) and replace the three values with what you entered when you registered:

```
Subject: Verification code for my ePost TEST tenant

Hello

I am onboarding myself to the ePost TEST environment and need a
verification code for my tenant.

It concerns the following tenant:

  Company name:    Example AG
  Company address: Teststrasse 1, 1001 Fribourg
  User name:       hans.muster@epost.ch

Best regards
```

You get the code in a reply. With it, sign in at `test.klara-epost.tech` using your sender account and enter the code to verify the company. Then the letterbox endpoints work on the test environment.

#### What you can actually test

| Channel | On the test environment |
|---|---|
| ePost digital letterbox | **Self-service.** Works as soon as you are onboarded |
| eBill | Not possible. Ask [enterprise support](mailto:support.enterprise@epostservice.ch) for options |
| SMS | Possible, but not self-service. Ask [enterprise support](mailto:support.enterprise@epostservice.ch) |
| Email | Possible, but only with a special test domain. Ask [enterprise support](mailto:support.enterprise@epostservice.ch) |
| Physical letter | **Self-service.** Nothing is printed or posted on the test environment. Run print tests on production, with letters to addresses of your own |

### Production environment

Self-service, in four steps:

1. Register a company account at `app.epost.ch`.

2. Enter and verify your company's postal address. The verification code comes by letter.

3. Subscribe to the **ePost SmartSend** widget. It unlocks sending, the preview services, monitoring and standard identity matching, and gives you the interface for monitoring your sendings.

4. Optional: subscribe to the **Digital Letterbox** widget to receive digital letters for your company. It unlocks the letterbox endpoints.

Questions about onboarding go to [enterprise support](mailto:support.enterprise@epostservice.ch). For self-service customers, individual support is charged at CHF 200 per hour under the General Terms and Conditions.

### Accessing the letterbox with a private account

Private accounts are onboarded through the ePost mobile app and sign in with SwissID, which the API does not accept. To use the letterbox endpoints with a private tenant you first have to set a password:

1. Sign in at `app.epost.ch` with SwissID.

2. In the same browser, open the account page at [https://login.epost.ch/auth/realms/klara/account/](https://login.epost.ch/auth/realms/klara/account/) in a new tab, go to authentication and set a password.

3. Authenticate against the API with that email and password.
