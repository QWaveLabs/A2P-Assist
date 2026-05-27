# Use Case Selection Cheatsheet

Picking the wrong use case is the second most common rejection reason. Use this decision tree.

## Decision tree

```
Do you send ANY promotional content (sales, discounts, offers)?
├─ YES → Are you ALSO sending non-promotional (appointments, alerts)?
│        ├─ YES → Mixed
│        └─ NO  → Marketing
└─ NO  → What kind of non-promotional?
         ├─ Login codes / OTP only → 2FA
         ├─ Account security alerts → Account Notification
         ├─ Shipping / delivery → Delivery Notification
         ├─ Support conversations → Customer Care
         ├─ Fraud warnings → Fraud Alert
         └─ Variety of transactional → Transactional Notifications
```

## Use case definitions

| Use Case | What it covers | Typical examples |
|---|---|---|
| **2FA** | One-time passcodes for login/transaction verification ONLY | "Your code is 123456" |
| **Account Notification** | Non-promotional account-related alerts | Password reset confirmation, profile changes, security alerts |
| **Customer Care** | Two-way support conversations | Answering inquiries, ticket updates, troubleshooting |
| **Delivery Notification** | Shipping / delivery status | Shipped, out for delivery, delivered, exception |
| **Fraud Alert** | Suspicious activity warnings | "Did you try to log in from X location?" |
| **Higher Education** | College/university messaging | Tuition reminders, class updates, campus alerts |
| **Marketing** | Promotional content | Sales, discounts, special offers, seasonal promos |
| **Mixed** | Combines 2+ of the above | Marketing + Transactional in one campaign |
| **Polling/Voting** | Surveys, polls (non-political) | "Rate your experience 1-5" |
| **Political** | Campaign / advocacy / election | Fundraising, GOTV |
| **Public Service Announcement** | Community alerts | Weather, safety, public health |
| **Security Alert** | System compromise notifications | "Your password may have been exposed in breach" |
| **Low Volume** | Multiple types, low send volume | Multi-purpose campaigns for small businesses |
| **Sole Proprietor** | Sole proprietorship brand | Individuals running an LLC or DBA |

## When to use Mixed

Pick Mixed if:
- You'll send marketing AND transactional from the same number
- You can't cleanly separate the message types in advance

Cost trade-off: Mixed campaigns have higher per-message carrier fees and lower throughput than single-purpose campaigns. Only use Mixed if you genuinely send multiple types.

## When to use Low Volume

Pick Low Volume if:
- Total monthly volume across all message types will be under ~6,000 SMS
- You want lower setup cost
- You don't need high throughput

## When to use Sole Proprietor

Pick Sole Proprietor if:
- Your business is registered as a sole proprietorship
- You don't have an EIN or are operating under your SSN
- The brand is a single-person operation

Sole Proprietor brands have lower trust scores and lower throughput by default, but the registration is simpler and cheaper.

## Special use cases that need extra approval

These can yield higher throughput / lower carrier fees but require additional vetting:

- Charity / 501(c)(3)
- Emergency services
- K-12 education
- Direct Lending (requires explicit disclosure -- write "Direct Lending" in the description even for OTP-only)

## Common mistakes

❌ Picking 2FA but also sending appointment reminders -- 2FA is OTP-only, no other content
❌ Picking Marketing but only sending appointment confirmations -- pick Account Notification or Mixed
❌ Picking Customer Care for outbound broadcast messaging -- Customer Care is for two-way support
❌ Picking Mixed when you only send marketing -- you'll pay more for no reason
❌ Picking Transactional and sending any promo content -- carrier flags as "non-conforming use"

## The matching rule

Once you pick a use case, every other field must reflect it:

| Use Case | Description must contain | Samples must contain |
|---|---|---|
| Marketing | "marketing and promotional" | Promo content |
| Customer Care | "customer support" / "inquiries" | Two-way conversational |
| Account Notification | "account alerts" / "non-promotional" | Account security/changes |
| 2FA | "one-time passcode" / "verification" | OTP codes only |
| Delivery Notification | "shipping" / "delivery" | Shipping status |
| Mixed | List of all types being sent | At least one sample per type |
