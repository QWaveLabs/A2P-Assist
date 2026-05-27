# Privacy Policy Required Snippets

Carriers grep Privacy Policies for specific phrases. If these are missing, the campaign fails for "opt-in data shared with third parties" regardless of the actual policy intent. Add or audit these snippets.

## Required snippet #1: CTIA "no mobile sharing" sentence

This sentence must appear in the SMS section of the Privacy Policy. Either of these variants works:

**Variant A (most carrier-friendly):**
```
No mobile information will be shared with third parties/affiliates for marketing/promotional purposes. Information sharing to subcontractors in support services, such as customer service, is permitted. All other use case categories exclude text messaging originator opt-in data and consent; this information will not be shared with any third parties.
```

**Variant B (shorter, also accepted):**
```
No mobile information will be sold or shared with third parties or affiliates for marketing or promotional purposes.
```

**Variant C (Twilio-preferred wording):**
```
All the above categories exclude text messaging originator opt-in data and consent; this information won't be shared with any third parties.
```

## Required snippet #2: Service provider clarification

If the Privacy Policy mentions sharing data with service providers (GoHighLevel, Twilio, ElevenLabs, etc.), append this sentence to that section:

```
SMS opt-in data and consent information is processed by our service providers solely to deliver the messages you have requested and is never sold, rented, traded, or shared with third parties or affiliates for marketing or promotional purposes.
```

This belt-and-suspenders sentence prevents fast-scanning reviewers from misreading service-provider language as "shared with third parties."

## Required snippet #3: SMS program details

Within the SMS section of the Privacy Policy, include:

```
By opting in to our SMS program, you agree to receive recurring automated text messages from {BRAND}, including {NOTIFICATION_TYPES}.

Message frequency: {FREQUENCY}.

To opt out: Reply STOP to any message at any time. You will receive a confirmation and no further marketing messages will be sent.

For help: Reply HELP or call us at {PHONE}.

Message and data rates may apply.
```

## What the full Privacy Policy structure should look like

```
1. Information We Collect
2. How We Collect Your Information
3. How We Use Your Information
4. SMS Messaging Program          ← CTIA sentence lives here
5. How We Share Your Information   ← Service provider sentence lives here
6. State-specific compliance (CCPA, NY SHIELD, etc.)
7. Data Retention
8. Cookies & Website Analytics
9. Children's Privacy
10. Your Rights
11. Changes to This Policy
12. Contact Us
```

## Effective Date / Last Updated

Include both at the top:
```
**Effective Date:** {DATE} · **Last Updated:** {DATE}
```

Carriers occasionally reject policies dated more than 1-2 years ago as "stale." Refresh the date when material changes are made.
