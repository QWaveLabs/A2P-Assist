# CTIA-Required Language Reference

The exact phrases carriers grep for. Get any of these wrong and you fail.

## "Message and data rates may apply" -- MUST be verbatim

✅ Accepted variants:
- "Message and data rates may apply"
- "Msg & data rates may apply"
- "Msg and data rates may apply"

❌ Rejected variants (instant fail):
- "Standard message rates apply"
- "Standard rates apply"
- "Carrier rates apply"
- "Normal messaging rates apply"
- "Texting fees may apply"

Reason: any use of "standard" implies the existence of "premium" rates, which are forbidden in the US 10DLC ecosystem.

## "Consent is not a condition of purchase" -- required for Marketing

This phrase or equivalent must appear in:
- The opt-in CTA on the web form
- The SMS section of the Terms of Service

Accepted variants:
- "Consent is not a condition of purchase"
- "You do not need to consent to receive messages to make a purchase"
- "Your consent to receive SMS marketing messages is not a condition of purchase"

## HELP keyword response -- required

Must be included in the CTA AND auto-replied to. The auto-reply must contain:
- Brand name
- One support contact method (phone, email, or URL)
- "Msg & data rates may apply"
- "Reply STOP to cancel" (or equivalent)

## STOP keyword response -- required

Must be included in the CTA AND auto-replied to. The auto-reply must contain:
- Brand name
- Confirmation of unsubscribe
- Statement that no further messages will be sent

Forbidden in STOP responses:
- ❌ Asking the user to re-confirm
- ❌ Offering "wait, here's a deal if you stay"
- ❌ Sending any marketing content
- ❌ Delaying the unsubscribe

## CTIA "no mobile sharing" sentence -- Privacy Policy required

The exact sentence carriers grep for (variants accepted):

```
No mobile information will be shared with third parties/affiliates for marketing/promotional purposes.
```

Or longer form:

```
All the above categories exclude text messaging originator opt-in data and consent; this information won't be shared with any third parties.
```

Or belt-and-suspenders:

```
SMS opt-in data and consent information is processed by our service providers solely to deliver the messages you have requested and is never sold, rented, traded, or shared with third parties or affiliates for marketing or promotional purposes.
```

## Frequency disclosure -- required

Must give a specific number or "varies" with context. Accepted:
- "Up to 12 messages per month"
- "1-4 messages per order"
- "Message frequency varies"
- "Up to 4 msgs/week"

NOT accepted:
- ❌ Silence (missing entirely)
- ❌ "Sometimes"

## Frequency disclosure in samples

If your CTA says "Up to 12 messages per month", your samples should be consistent (don't include 5 different per-day samples that suggest much higher frequency).

## "Recurring" / "automated" language -- required for recurring campaigns

The opt-in CTA must inform the user that the messages are recurring and automated. Examples:

- "I agree to receive recurring automated marketing messages"
- "I agree to receive recurring automated text messages"

Not enough:
- ❌ "I agree to receive text messages" (doesn't disclose recurring or automated)
- ❌ "I agree to be contacted by text" (vague)

## Privacy Policy + Terms links -- required in CTA

The opt-in CTA must include working hyperlinks to:
- Privacy Policy
- Terms of Service (or "SMS Terms" / "Messaging Terms")

Both links must be in the same checkbox label or immediately adjacent.

## Spanish-language considerations (if bilingual)

Keep these phrases in English in BOTH language versions (carrier keyword recognition is English-based):
- "Msg & data rates may apply"
- "Reply HELP for help, STOP to cancel"

Translate the rest of the CTA to Spanish. Provide Spanish opt-out keywords in Terms (PARE, DETENER, CANCELAR, BAJA, ALTO) alongside the English ones.

## Phrases that look helpful but cause rejections

These read like compliance language but actually fail review:

- ❌ "By providing your phone number, you consent to receive messages" -- consent must be a separate action (checkbox)
- ❌ "I agree to the Terms of Service including SMS communications" -- bundled consent
- ❌ "We may text you about your order" (no opt-in language, no rates, no STOP, no frequency)
- ❌ "Standard message and data rates may apply" -- "standard" is forbidden
- ❌ "Phone number required to receive the discount" -- forced opt-in
