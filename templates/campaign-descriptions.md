# Campaign Description Templates by Use Case

The Use Case Description / Campaign Description field is one of the three highest-scrutinized fields. It must answer who-sends, who-receives, why, and match the use case dropdown.

## Universal template

```
Messages are sent by {FULL_LEGAL_NAME} to {AUDIENCE} who have opted in via {OPT_IN_METHOD} at {OPT_IN_URL}. Messages include {USE_CASE_WORD} content such as {SPECIFIC_EXAMPLES}. {FREQUENCY}. Consent is not a condition of purchase and is collected on a standalone checkbox, not bundled with our Terms of Service. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Marketing

```
Messages are sent by {FULL_LEGAL_NAME} to customers and prospects who have opted in via a separate, optional, unchecked marketing consent checkbox on our public web form at {OPT_IN_URL}. Consumers may also opt in by texting the keyword {KEYWORD} to our number, verbally in person at our location, or by submitting a Meta Lead Ad with the SMS opt-in option selected. Messages include marketing and promotional content such as sales, discounts, special offers, seasonal promos, and service reminders, along with appointment confirmations and referral program updates. Up to {N} messages per month. Consent is not a condition of purchase and is collected on a standalone checkbox, not bundled with our Terms of Service. Privacy Policy: {PRIVACY_URL}. Terms of Service: {TERMS_URL}.
```

## Customer Care

```
Messages are sent by {FULL_LEGAL_NAME} to existing customers who have opted in via a customer support inquiry form at {OPT_IN_URL} or by initiating a text conversation with our support line at {PHONE}. Messages include customer care content such as responses to support inquiries, follow-up on open tickets, scheduling, and order/service status. Up to {N} messages per support thread. Consent is collected on a standalone checkbox or by the customer initiating the conversation. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Account Notification

```
Messages are sent by {FULL_LEGAL_NAME} to authenticated customers who have opted in during account creation at {OPT_IN_URL}. Messages include non-promotional account notifications such as security alerts, password reset confirmations, profile change notifications, and fraud warnings. Frequency varies based on account activity. Consent is collected on a standalone checkbox during signup. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## 2FA / Authentication

```
Messages are sent by {FULL_LEGAL_NAME} to users who initiate a login or sensitive transaction at {LOGIN_URL}. Messages contain one-time passcodes (OTP) for two-factor authentication only -- no promotional content. Frequency: one message per login attempt. Users opt in by enabling 2FA in their account settings. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Delivery Notification

```
Messages are sent by {FULL_LEGAL_NAME} to customers who provided their phone number at checkout at {OPT_IN_URL} and opted in to delivery updates. Messages include shipping confirmations, out-for-delivery alerts, delivery confirmations, and delivery exceptions. Frequency: 1-4 messages per order. Consent is collected via a separate, unchecked checkbox at checkout. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Mixed

```
Messages are sent by {FULL_LEGAL_NAME} to customers and prospects who have opted in via a separate, optional, unchecked consent checkbox on our public web form at {OPT_IN_URL}. This is a Mixed-use campaign covering both promotional and transactional message types. Marketing messages include {MARKETING_TYPES}. Transactional messages include {TRANSACTIONAL_TYPES}. Up to {N} marketing messages per month plus transactional messages as triggered by customer activity. Consent is not a condition of purchase. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Sole Proprietor

```
Messages are sent by {FULL_LEGAL_NAME}, a sole proprietorship, to customers and prospects who have opted in via a separate, optional, unchecked consent checkbox on our public web form at {OPT_IN_URL}. Messages include {USE_CASE_DESCRIPTION}. Up to {N} messages per month. Low-volume campaign appropriate for Sole Proprietor brand classification. Consent is not a condition of purchase. Privacy Policy: {PRIVACY_URL}. Terms: {TERMS_URL}.
```

## Anti-patterns to avoid in descriptions

❌ "We send texts to people." (too vague)
❌ "John Smith at 555-123-4567 receives reminders." (contains PII)
❌ "Messages are sent by {ISV_NAME} to dental patients." (ISV registered instead of end business -- ISV must register each client brand separately, NOT register itself as the brand)
❌ "Customers opt in via our chat widget." (chat widgets fail review)
❌ "By submitting this form, customers automatically opt in to marketing." (bundled consent, not separate)
❌ "Phone number is required to complete purchase, customer agrees to receive SMS." (forced opt-in, violates "not a condition of purchase")
