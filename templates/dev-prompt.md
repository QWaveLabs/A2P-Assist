# Developer Handoff Prompt Template

Use this template when generating the prompt the user will paste to their developer (or to their developer's Claude). Fill in the `{VARIABLES}` and remove the example callouts.

---

```
Hey, I need you to make these changes to {DOMAIN} for an A2P 10DLC SMS campaign submission. Please do all of them, EN and ES (if bilingual), then ping me back when production reflects the changes.

================================================================
CHANGE 1: Rebuild the /contact page
================================================================

Delete everything currently on the contact page (chat widget, pop-up, standalone disclaimer, etc.) and replace it with a real, visible web form.

FORM FIELDS (in this order):
- First Name           [required]
- Last Name            [required]
- Email                [required]
- Phone (optional)     [OPTIONAL -- label literally "Phone (optional)". Form must submit successfully when this field is blank.]
- {Service dropdown}   [optional]
- Message / Notes      [optional, textarea]

CHECKBOXES -- three separate controls, all UNCHECKED by default:

----- Checkbox 1: SMS consent (OPTIONAL, unchecked by default) -----

☐ Yes, send me text messages from {BRAND}.

By checking this box, I agree to receive recurring automated marketing and promotional text messages ({NOTIFICATION_TYPES}) from {FULL_LEGAL_NAME} at the mobile number I provided. {FREQUENCY}. Consent is not a condition of purchase. Msg & data rates may apply. Reply HELP for help, STOP to cancel. View our Privacy Policy (link to /privacy) and SMS Terms (link to /terms).

Bold "Consent is not a condition of purchase." and "Msg & data rates may apply." visually.

----- Checkbox 2: Email marketing (OPTIONAL, unchecked by default) -----

☐ Send me email updates about specials, tips, and seasonal promos from {BRAND}. You can unsubscribe at any time.

----- Checkbox 3: Terms agreement (REQUIRED, unchecked by default) -----

☐ I agree to the Terms of Service (link to /terms) and Privacy Policy (link to /privacy).

BEHAVIOR RULES (carriers will literally test these):
- All three checkboxes visible directly on the page, not behind a modal or expandable.
- SMS consent must NOT be bundled into the Terms box (separate checkbox).
- "Consent is not a condition of purchase" must have visible weight (bold).
- "Msg & data rates may apply" must appear verbatim (do not change to "standard rates" or "carrier rates").
- Privacy and Terms links open the correct live pages.
- Submitting with phone blank → form accepts, no SMS enrollment.
- Submitting with phone filled + SMS unchecked → form accepts, no SMS enrollment.
- Submitting with phone filled + SMS checked → form accepts, SMS enrollment triggered in {CRM}.

Keep EN and ES versions in sync. For ES, translate the labels but KEEP "Msg & data rates may apply" and "Reply HELP for help, STOP to cancel" in English (carriers do keyword recognition in English).

================================================================
CHANGE 2: Update /privacy (Privacy Policy)
================================================================

Find Section 5 (or whatever section is titled "How We Share Your Information" or equivalent). At the very end of that section, append this exact sentence as a new paragraph:

"SMS opt-in data and consent information is processed by our service providers solely to deliver the messages you have requested and is never sold, rented, traded, or shared with third parties or affiliates for marketing or promotional purposes."

Also confirm the SMS section (typically Section 4) contains the CTIA sentence:

"No mobile information will be shared with third parties/affiliates for marketing/promotional purposes."

If it's missing, add it. Both sentences should appear -- belt and suspenders.

Mirror to ES Privacy.

================================================================
CHANGE 3: Update /terms (Terms of Service)
================================================================

(a) Immediately after the opening welcome paragraph, add this new paragraph with a working hyperlink:

EN: "These Terms should be read together with our Privacy Policy, which explains how we collect, use, and protect your information."
(Hyperlink "Privacy Policy" to {PRIVACY_URL})

ES: "Estos Términos deben leerse junto con nuestra Política de Privacidad, que explica cómo recopilamos, usamos y protegemos tu información."
(Hyperlink "Política de Privacidad" to {ES_PRIVACY_URL})

(b) In Section 3.1 (SMS Messaging Program description), at the end of the section, add this sentence with a hyperlink:

EN: "For details on how we handle SMS opt-in and consent data, see our Privacy Policy."
ES: "Para más detalles sobre cómo manejamos los datos de opt-in y consentimiento de SMS, consulta nuestra Política de Privacidad."

(c) In Section 3.2 (How to Opt In), update the bulleted list to reflect the new web form:

"You may opt in to our SMS program by:
- Checking the SMS consent box on our contact form at {DOMAIN}/contact (the box is unchecked by default; checking it is your voluntary choice)
- Texting {KEYWORD} to our SMS number (number will be published once carrier approval is complete)
- Providing your phone number in person at the shop and verbally agreeing to receive messages
- Filling out a Meta Lead Ad form with the SMS opt-in option selected"

================================================================
CHANGE 4: Homepage cleanup (only if applicable)
================================================================

[Include any of these that apply -- delete the rest:]

- Replace "Hours coming soon" with actual hours: {HOURS}
- Show the full address (street + city + state + ZIP), not abbreviated
- Hide or remove any "coming soon" features (e.g., "AI-guided diagnostic -- coming soon")
- Confirm every internal link on the homepage loads a real page (no 404s, no stubs)

Reason: carriers reject any site that looks "under construction" or incomplete.

================================================================
WHEN DONE
================================================================

Please confirm:
1. /contact has the new form live (EN + ES) and submits successfully with phone blank
2. /privacy has the appended sentence in Section 5 (or equivalent)
3. /terms has a hyperlink to /privacy in two spots (opening paragraph and Section 3.1)
4. Homepage has no "coming soon" text and shows the full address
5. All changes deployed to production

Once everything is live, ping me back so I can submit the A2P campaign.

Thanks!
```
