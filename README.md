# A2P-Assist

A Claude Code skill that walks you through A2P 10DLC SMS campaign registration end-to-end. Built from real submission experience across multiple GoHighLevel, Twilio, and TextGrid campaigns.

## What this is for

Getting A2P SMS campaigns approved on the first or second try -- without burning days on rejection-and-resubmission loops. Covers Twilio, GoHighLevel, TextGrid, Bandwidth, and Telnyx (the field names differ but the content rules are identical).

## How to invoke

In a Claude Code session:
- Mention "A2P", "10DLC", "SMS campaign rejection", "TCR", "carrier registration", or paste a rejection screenshot -- the skill should auto-fire.
- Or explicitly: "Use the A2P-Assist skill"

## Structure

```
A2P-Assist/
├── SKILL.md                      # Main workflow (Phase 0-7)
├── README.md                     # This file
├── templates/
│   ├── contact-form-spec.md      # Exact form spec (3 checkboxes, optional phone)
│   ├── dev-prompt.md             # Copy-paste prompt for handoff to a developer
│   ├── ghl-submission.md         # Field-by-field copy for the platform's form
│   ├── privacy-policy-snippets.md
│   ├── terms-snippets.md
│   ├── sample-messages.md        # Sample message templates by use case
│   └── campaign-descriptions.md  # Campaign description templates by use case
└── references/
    ├── rejection-codes.md        # 30890, 30896, 30898, etc. + fix paths
    ├── required-language.md      # CTIA-required exact phrases
    └── use-case-cheatsheet.md    # Marketing vs Mixed vs 2FA decision tree
```

## The workflow at a glance

1. **Triage** -- 7 questions (platform, use case, rejection reason, brand, opt-in method, etc.)
2. **Site audit** -- Firecrawl scrapes homepage + /contact + /privacy + /terms (+ /es/* if bilingual), produces a pass/fail table
3. **Diagnose** -- map rejection code to fix path, identify the broken corners of the use-case/CTA/Privacy triangle
4. **Dev prompt** -- generate copy-pasteable instructions for the user's developer
5. **Verify** -- re-scrape after dev says done, confirm every row passes
6. **Submission walkthrough** -- field-by-field exact copy for each form field on the platform
7. **Pre-submit check** -- incognito test of all URLs, final consistency sweep
8. **Post-submit** -- monitor for approval; if rejected, loop back with new rejection text

## Hard rules

1. NEVER recommend chat widgets for opt-in
2. NEVER bundle SMS consent with Terms of Service
3. NEVER let the phone field be required
4. NEVER allow pre-checked SMS consent
5. NEVER write "standard rates apply"
6. NEVER let "coming soon" stay on the homepage
7. ALWAYS verify the URL loads cleanly in incognito before recommending submission
8. ALWAYS use the consumer-facing brand in samples (not the legal entity alone)
9. ALWAYS match the use case word to the CTA and samples
10. ALWAYS confirm the CTIA "no mobile sharing" sentence is in the Privacy Policy

## Installation as a loadable skill

Currently saved at `/Users/rob/Desktop/claudeproj/A2P-Assist/`. To make it auto-loadable as a skill across all Claude Code sessions, symlink to the skills directory:

```bash
ln -s /Users/rob/Desktop/claudeproj/A2P-Assist ~/.claude/skills/A2P-Assist
```

Or copy:

```bash
cp -r /Users/rob/Desktop/claudeproj/A2P-Assist ~/.claude/skills/A2P-Assist
```

After either, the skill becomes invokable via `Skill` tool with `skill: "A2P-Assist"` and will appear in the available-skills list.

## Source experience

Built from a real local-services campaign that was rejected twice via GoHighLevel's default chat-widget opt-in flow before being rebuilt with a proper public web form, a standalone SMS consent checkbox, and a CTIA-compliant Privacy Policy. The rebuild closed every gap identified in the Twilio A2P 10DLC Campaign Approval Best Practices article and the Salesforce A2P 10DLC Campaign Guide.

## License

MIT -- use it, fork it, ship it.
