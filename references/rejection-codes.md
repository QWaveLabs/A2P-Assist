# A2P 10DLC Rejection Codes & Fixes

Quick lookup for common rejection codes. When the user pastes a rejection, match the code and follow the fix path.

## 30890 - Brand registration mismatch

**Means**: EIN, legal name, or website doesn't match official records, OR the brand registered is an ISV/platform instead of the end business.

**Fix path**:
1. Verify EIN with SunBiz / Secretary of State
2. Confirm legal name in registration matches state records exactly (no abbreviations)
3. Confirm registered website is the END BUSINESS website, not the platform/agency
4. If registered as ISV, re-register as Standard Brand for the actual business

---

## 30896 - Opt-in error / "Opt-in message workflow is insufficient for campaign type and consent is required, or opt-in is shared with third parties"

**Means**: One or more of:
- Opt-in language doesn't match the selected use case (e.g., picked Marketing but CTA only mentions "appointments")
- Privacy Policy missing CTIA "no mobile sharing" sentence
- Opt-in happens via chat widget / pop-up / login-gated page (reviewer can't verify)
- SMS consent bundled with ToS
- Phone field required, not optional
- Pre-checked consent boxes

**Fix path**:
1. Replace chat widget with a public web form on `/contact`
2. Make SMS consent its own checkbox, separate from ToS
3. Add the CTIA "no mobile sharing" sentence to Privacy Policy
4. Make phone field optional
5. Ensure use case word ("marketing and promotional" for Marketing) appears verbatim in CTA
6. Resubmit with updated form live on production

(This is the most common rejection. Use the full dev prompt from `templates/dev-prompt.md`.)

---

## 30898 - Sample content doesn't match use case

**Means**: Sample messages contain promotional content but use case is Transactional, or vice versa.

**Fix path**:
1. Review use case dropdown
2. Rewrite samples from `templates/sample-messages.md` matching that use case
3. If sending both types, change use case to Mixed

---

## 30899 - Number type mismatch

**Means**: Toll-free number assigned to a 10DLC campaign, or vice versa.

**Fix path**: Use 10DLC numbers for 10DLC campaigns. Re-register on the correct registration path.

---

## 31702 - Phone number not registered

**Means**: Number isn't associated with an approved campaign.

**Fix path**: Assign the number to the approved campaign in the platform's number pool.

---

## "Forbidden message category" rejections (no specific code, manual review)

**Means**: Use case is in the SHAFT-C category (Sex, Hate, Alcohol, Firearms, Tobacco, Cannabis) or other forbidden content.

**Fix path**: Most carriers prohibit messaging for these categories on 10DLC. Use compliant alternatives (toll-free with strict vetting, short codes with carrier pre-approval), or change the messaging strategy.

Forbidden categories on 10DLC:
- Cannabis (even where state-legal)
- CBD
- Prescription drugs (unless via verified pharmacy)
- Hate speech
- Sexual content
- Gambling (varies)
- Loan sharking / payday lending (Direct Lending vertical requires special approval)
- Get-rich-quick / MLM
- "Free" prize / sweepstakes scams
- Debt collection / credit repair (varies)

---

## "Website doesn't load / under construction / coming soon"

**No specific code** but extremely common. Reviewer opens the URL and:
- Page returns 4xx or 5xx
- Page shows "Coming Soon" / "Under Construction"
- Page has "Lorem ipsum" or placeholder content
- Page redirects to a 3rd party platform unrelated to the brand
- SSL warning / cert expired

**Fix path**:
1. Open the homepage, contact page, privacy, and terms in incognito
2. Confirm each loads in under 3 seconds with no errors
3. Remove any "coming soon" text anywhere on the homepage
4. Replace placeholder content with real content
5. Ensure all internal links are functional

---

## "Privacy Policy doesn't meet requirements"

**Means**: Privacy Policy is missing the CTIA "no mobile sharing" sentence, OR doesn't disclose SMS data handling, OR is the same as Terms (must be separate pages).

**Fix path**:
1. Add the CTIA sentence (see `templates/privacy-policy-snippets.md`)
2. Add a dedicated SMS section
3. Ensure Privacy Policy is at its own URL, separate from Terms
4. Date both Privacy and Terms within the last 2 years

---

## "Terms of Service missing required elements"

**Means**: Terms don't include SMS program details, don't link to Privacy Policy, or both.

**Fix path**:
1. Add SMS section using `templates/terms-snippets.md`
2. Add hyperlink to Privacy Policy near top AND in SMS section
3. Include HELP/STOP keywords, frequency, "Msg & data rates may apply"

---

## "Sample message content concerns"

**Means**: Samples contain shortened URLs (bit.ly, tinyurl), redirect domains, or non-brand URLs.

**Fix path**: Replace all URLs in samples with the brand's own domain. Never use URL shorteners.

---

## "Throughput / volume limits exceeded"

**Means**: Brand trust score is low and the campaign is configured for higher throughput than allowed.

**Fix path**: Lower frequency claims in description and samples. Consider Low Volume use case or paid Vetting ($40) to raise trust score.

---

## Catch-all "Carrier rejected" (Verizon / AT&T / T-Mobile / US Cellular)

Each carrier can independently reject. The platform usually surfaces the carrier-specific reason.

**Fix path**:
- Verizon rejections often relate to opt-in clarity
- AT&T rejections often relate to use case alignment
- T-Mobile rejections often relate to compliance language

In all cases, work back through the standard checklist: form, Privacy, Terms, use case, samples. Resubmit. Each carrier reviews independently and rejection by one carrier doesn't kill the whole campaign on others.
