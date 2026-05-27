# Contact Form Spec (drop into any website)

This is the carrier-compliant form spec that gets A2P 10DLC Marketing campaigns approved. Tweak only the brand/legal-entity/frequency variables.

## Variables to fill in

- `{BRAND}` -- consumer-facing brand (e.g., "Acme Auto Services")
- `{LEGAL_ENTITY}` -- registered legal entity (e.g., "Acme Holdings LLC")
- `{FULL_NAME}` -- "{LEGAL_ENTITY} dba {BRAND}" (e.g., "Acme Holdings LLC dba Acme Auto Services")
- `{FREQUENCY}` -- e.g., "Up to 12 messages per month"
- `{PRIVACY_URL}` -- e.g., "https://example.com/privacy"
- `{TERMS_URL}` -- e.g., "https://example.com/terms"
- `{NOTIFICATION_TYPES}` -- the actual list of message types you'll send (must include marketing words if registering Marketing use case)

## Required fields (in this order)

| Field | Required? | Notes |
|---|---|---|
| First Name | Required | |
| Last Name | Required | |
| Email | Required | OK to require; CAN-SPAM lets you market to inquirers if there's an unsubscribe in every email |
| **Phone (optional)** | **OPTIONAL** | Label literally "Phone (optional)". Form must submit when blank. |
| Service / Topic dropdown | Optional | Helps qualify inquiries |
| Message / Notes | Optional | Textarea |

## Three separate checkboxes (in this order, all UNCHECKED by default)

### Checkbox 1: SMS consent (OPTIONAL)

```
☐ Yes, send me text messages from {BRAND}.

By checking this box, I agree to receive recurring automated marketing and promotional text messages ({NOTIFICATION_TYPES}) from {FULL_NAME} at the mobile number I provided. {FREQUENCY}. Consent is not a condition of purchase. Msg & data rates may apply. Reply HELP for help, STOP to cancel. View our Privacy Policy ({PRIVACY_URL}) and SMS Terms ({TERMS_URL}).
```

**Bold these phrases visually**:
- "Consent is not a condition of purchase."
- "Msg & data rates may apply."

### Checkbox 2: Email marketing (OPTIONAL)

```
☐ Send me email updates about specials, service tips, and seasonal promos from {BRAND}. You can unsubscribe at any time.
```

### Checkbox 3: Terms agreement (REQUIRED)

```
☐ I agree to the Terms of Service ({TERMS_URL}) and Privacy Policy ({PRIVACY_URL}).
```

## Form behavior rules

These must all be enforceable by the form code:

- All 3 checkboxes start unchecked. None pre-checked.
- Only checkbox 3 (ToS) is required to submit.
- Form must accept submission with phone blank.
- Form must accept submission with SMS box unchecked (phone goes to CRM but not SMS list).
- If phone is filled AND SMS box is checked → enroll in SMS.
- If phone is filled AND SMS box is unchecked → store phone but do NOT enroll in SMS.
- SMS checkbox label must be the SAME visual control as the SMS opt-in (not buried inside the ToS box label).
- The label text must be visible on the page (not hidden behind a tooltip or expandable).
- Privacy and Terms links must work and open the correct pages.

## Spanish version (if bilingual)

Translate the labels but **keep these phrases in English** because carriers do keyword recognition in English:
- "Msg & data rates may apply"
- "Reply HELP for help, STOP to cancel"

Example Spanish SMS checkbox label:

```
☐ Sí, envíenme mensajes de texto de {BRAND}.

Al marcar esta casilla, acepto recibir mensajes de texto automatizados recurrentes de marketing y promocionales ({NOTIFICATION_TYPES_ES}) de {FULL_NAME} al número móvil que proporcioné. {FREQUENCY_ES}. El consentimiento no es condición para una compra. Msg & data rates may apply. Reply HELP for help, STOP to cancel. Consulta nuestra Política de Privacidad ({PRIVACY_URL_ES}) y los Términos SMS ({TERMS_URL_ES}).
```
