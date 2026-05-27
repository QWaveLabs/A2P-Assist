# Platform Submission Fields (GHL / Twilio / TextGrid)

Field-by-field copy templates. Variables in `{BRACES}` get filled per business. Field names vary across platforms but the content rules are identical.

## 1. Use Case / Campaign Use Case (dropdown)

Pick the one that matches the actual content of your messages. Most local service businesses doing promos: **Marketing**. See `references/use-case-cheatsheet.md` for the full list and decision tree.

## 2. Use Case Description / Campaign Description

**Limits**: typically 40-4096 chars. **Must include**: who sends, who receives, why, opt-in URL, frequency, use case word matching the dropdown.

Template:

```
Messages are sent by {FULL_LEGAL_NAME} to customers and prospects who have opted in via a separate, optional, unchecked {USE_CASE_WORD} consent checkbox on our public web form at {OPT_IN_URL}. Consumers may also opt in by texting the keyword {KEYWORD} to our number, verbally in person at our location in {CITY} {STATE}, or by submitting a Meta Lead Ad with the SMS opt-in option selected. Messages include {USE_CASE_WORD} content such as {EXAMPLES}, along with {ANY_OTHER_TYPES}. {FREQUENCY}. Consent is not a condition of purchase and is collected on a standalone checkbox, not bundled with our Terms of Service. Privacy Policy: {PRIVACY_URL}. Terms of Service: {TERMS_URL}.
```

**Hard rules**:
- The word in `{USE_CASE_WORD}` must match the dropdown. Marketing → "marketing and promotional". Mixed → list the types.
- Never use the phrase "chat widget" or "pop-up" -- those flag as non-compliant opt-in surfaces.
- Never include PII (real consumer names, real phone numbers).
- Always include the Privacy and Terms URLs at the end.

## 3. Sample Messages (2-5 required, usually 2)

Every sample must include:
- The consumer-facing brand name (not the legal entity alone)
- "Msg & data rates may apply" in at least one
- HELP and STOP in at least one
- Real address, phone, or URL (proves real local business)
- `[Name]` or `[Date]` as placeholders for dynamic content (NEVER real PII)

### Marketing sample template

```
{BRAND}: {Specific promo} - {Offer details} at {Address}. Book at {URL} or call {Phone}. Reply HELP for help, STOP to cancel. Msg & data rates may apply.
```

### Service reminder sample template

```
{BRAND}: Hi [Name], based on your last visit your {Item} is due for {Service}. Save {%} if you book this week at {URL} or call {Phone}. Reply HELP for help, STOP to cancel. Msg & data rates may apply.
```

### Appointment confirmation sample template

```
{BRAND}: Your appointment is confirmed for [Date] at [Time]. Reply to reschedule or call {Phone}. Reply HELP for help, STOP to cancel.
```

## 4. Additional Message Details checkboxes

| Checkbox | Check it if... |
|---|---|
| Embedded link | Any sample contains a URL → **YES** |
| Embedded phone number | Any sample contains a phone number → **YES** |
| Age-gated content | Alcohol / tobacco / firearms / gambling / cannabis / vape → YES, otherwise NO |
| Direct lending / financial | You arrange or offer loans (even just OTP for lending) → YES, otherwise NO |

## 5. Opt-In Method (dropdown)

- **Website Form** -- if web form (default for most)
- **Keyword / Text-in** -- if SMS keyword is the only method
- **Verbal** -- if collected on phone/in-person only (requires double opt-in for marketing)
- **Paper** -- if collected on physical form (requires hosted screenshot URL)
- **QR Code** -- if scan-to-subscribe (requires hosted screenshot URL)

## 6. Opt-In Form URL

The exact public URL where the form lives. Must be publicly accessible (no login), must load in incognito.

```
{OPT_IN_URL}
```

## 7. How do Contacts Opt-in to Messages? / Message Flow

This field is the single most-scrutinized text on the entire submission. Describe the form exactly as it appears on the live page, including the verbatim checkbox label.

Template:

```
Consumers opt in via a publicly accessible web form at {OPT_IN_URL}. The page contains a standalone, unchecked SMS consent checkbox positioned directly below the optional phone number field. This SMS checkbox is separate from the Terms of Service checkbox -- it is not bundled with any other agreement.

The SMS checkbox label reads verbatim: "Yes, send me text messages from {BRAND}. By checking this box, I agree to receive recurring automated marketing and promotional text messages ({NOTIFICATION_TYPES}) from {FULL_LEGAL_NAME} at the mobile number I provided. {FREQUENCY}. Consent is not a condition of purchase. Msg & data rates may apply. Reply HELP for help, STOP to cancel. View our Privacy Policy and SMS Terms."

The label contains direct links to {PRIVACY_URL} and {TERMS_URL}. The phone field is labeled "Phone (optional)" and the form submits successfully if it is blank or if the SMS box is unchecked. SMS opt-in is never required to use the website or complete any inquiry.

Consumers may also opt in by texting {KEYWORD} to our SMS number, by providing their phone number verbally in person at our location in {CITY} {STATE} and verbally agreeing to receive messages, or by submitting a Meta Lead Ad with the SMS opt-in option selected.
```

## 8. Opt-In Message (welcome text sent after subscribing)

**Limit**: typically 320 chars. **Required**: brand name, frequency, "Msg & data rates may apply", HELP, STOP.

```
{BRAND}: You're subscribed to marketing and service updates. {FREQUENCY_SHORT}. Msg & data rates may apply. Reply HELP for help, STOP to cancel.
```

## 9. Opt-In Keywords

```
{CUSTOM_KEYWORD}, START, YES, UNSTOP
```

(Custom keyword example: MAGIC, JOIN, SUBSCRIBE)

## 10. Help Keywords

```
HELP, INFO, SUPPORT
```

## 11. Help Message

**Required**: brand, one support method, opt-out instruction, rates disclosure.

```
{BRAND}: For support call {PHONE} or email {EMAIL}. Msg & data rates may apply. Reply STOP to cancel.
```

## 12. Opt-Out Keywords

English (always include these):
```
STOP, STOPALL, UNSUBSCRIBE, CANCEL, END, QUIT
```

Add Spanish if bilingual:
```
STOP, STOPALL, UNSUBSCRIBE, CANCEL, END, QUIT, PARE, DETENER, CANCELAR, BAJA, ALTO
```

## 13. Opt-Out Message

**Required**: brand, confirmation of unsubscribe, statement of no further messages.

```
{BRAND}: You have successfully unsubscribed and will receive no further messages from us.
```

## 14. Business Website Compliance Checklist (GHL-specific)

Check all that apply. Most local business sites can check ALL of these once the dev work is done:

- ✅ Live, publicly accessible, error-free
- ✅ Business name + contact details (address, email, phone) visible
- ✅ DBA / alternate names disclosed in footer or Privacy/Terms
- ✅ Business website URL + opt-in form URL provided
- ✅ Opt-in method clearly shown
- ✅ Opt-in flow includes message purpose, frequency, STOP/HELP, consent language
- ✅ Privacy Policy published + accessible from opt-in flow
- ✅ Terms of Service published + accessible from the website
- ✅ Website does not reference purchased/rented/affiliate lead lists
- ⚪ Social media icons link to brand's official pages -- only check if you actually have social icons on the site

Skip "age-gating" unless you sell age-restricted goods.
