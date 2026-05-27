# Sample Messages by Use Case

Carriers compare sample messages to the use case dropdown. Mismatches cause rejection. Use the templates that match your use case.

## Universal rules (apply to every sample)

1. Include the consumer-facing brand name at the start
2. Use `[Name]`, `[Date]`, `[Time]`, `[OrderID]` as placeholders (NEVER real PII)
3. Include "Msg & data rates may apply" in at least one sample
4. Include "Reply HELP for help, STOP to cancel" (or "Reply STOP to opt out") in at least one sample
5. Use a real URL, address, or phone in at least one sample to prove legitimacy
6. Keep each sample under ~160 chars when possible (single SMS segment)
7. Never write generic placeholder like "Here is your code" without brand context

## Marketing (MARKETING)

```
{BRAND}: Memorial Day special - $15 off any synthetic oil change this week at {ADDRESS}. Book at {URL} or call {PHONE}. Reply HELP for help, STOP to cancel. Msg & data rates may apply.
```

```
{BRAND}: Flash sale! 20% off all online orders for the next 24 hours. Shop now: {URL}. Reply HELP for help, STOP to cancel.
```

```
{BRAND}: Hi [Name], we miss you! Come back this week for 15% off your next service. Book: {URL}. Reply STOP to opt out.
```

## Customer Care (CUSTOMER_CARE)

```
{BRAND} Support: We've received your inquiry, and a team member will text you back from this number shortly. Reply HELP for help, STOP to cancel.
```

```
{BRAND}: Hi [Name], following up on your visit on [Date]. Any questions about the service? Reply here or call {PHONE}. Reply STOP to opt out.
```

## Account Notification (ACCOUNT_NOTIFICATION)

```
{BRAND}: Your account password was changed at [Time]. If this wasn't you, call {PHONE} immediately. Reply HELP for help, STOP to cancel.
```

```
{BRAND}: New device signed in to your account from [Location] at [Time]. If this wasn't you, secure your account at {URL}. Reply STOP to cancel.
```

## Delivery Notification (DELIVERY_NOTIFICATION)

```
{BRAND}: Good news! Your order #[OrderID] is out for delivery and should arrive today. Track at {URL}. Reply HELP for help, STOP to cancel.
```

```
{BRAND}: Your order #[OrderID] has shipped via [Carrier]. Estimated delivery: [Date]. Track: {URL}. Reply STOP to cancel.
```

## 2FA (TWO_FACTOR_AUTHENTICATION)

```
{BRAND}: Your one-time verification code is [Code]. Do not share this code with anyone. Code expires in 10 minutes.
```

```
{BRAND}: Use code [Code] to verify your login. If you did not request this, ignore this message.
```

(2FA samples don't need HELP/STOP -- carriers exempt 2FA from opt-out requirements since users initiate.)

## Fraud Alert (FRAUD_ALERT)

```
{BRAND}: Suspicious activity detected on your account at [Time]. If this wasn't you, call {PHONE} immediately. Reply STOP to cancel alerts.
```

## Appointment Reminders (often under Transactional or Mixed)

```
{BRAND}: Your appointment is confirmed for [Date] at [Time] at {ADDRESS}. Reply to reschedule or call {PHONE}. Reply HELP for help, STOP to cancel.
```

```
{BRAND}: Reminder: Your appointment is tomorrow at [Time]. Need to reschedule? Reply or call {PHONE}. Reply STOP to opt out.
```

## Service Reminders

```
{BRAND}: Hi [Name], based on your last visit your vehicle is due for an oil change. Save 10% if you book this week at {URL} or call {PHONE}. Reply HELP for help, STOP to cancel.
```

## Mixed (MIXED)

For Mixed use case, provide 2 samples that span 2 different message types (e.g., one marketing + one transactional). The Description must list all the types.

```
{BRAND}: Memorial Day special - $15 off synthetic oil changes this week. Book at {URL}. Reply HELP for help, STOP to cancel. (marketing example)

{BRAND}: Your appointment is confirmed for [Date] at [Time]. Reply to reschedule. (transactional example)
```

## Anti-patterns (carrier rejects these)

❌ "Here is your code." -- no brand, no context
❌ "Hi, is this the owner of 123 Oak St? I want to buy your house." -- cold outreach (forbidden)
❌ "Click this link: bit.ly/x7y9" -- URL shorteners are forbidden
❌ "Send $50 via Venmo to claim your prize" -- payment-collection messaging
❌ "Reply Y to confirm" without prior opt-in (this IS opt-in, not consent confirmation)
❌ Any sample containing a real consumer name or phone number (PII)
❌ "Standard rates apply" -- must be "Msg & data rates may apply" verbatim
