# CETV Campaigns for Claude

Advertise on CETV's network of digital screens in break rooms and venues, from a conversation with Claude.

- **Pick a package** — each with its own price, number of plays across the network, and duration.
- **Add your ad** — upload your JPG or PNG (1920×1080 landscape looks best).
- **Pay** — by card from a Stripe payment link (also emailed as an invoice), or with a promo code.
- **Track it** — ask how your campaign is doing to see plays delivered, updated hourly.

## What's included

| Component | What it does |
|---|---|
| **CETV connector** | Connects Claude to CETV's server at https://mcp.cetvnow.com/mcp. You sign in with your email (a one-time code) the first time it's used. |
| **`new-campaign` skill** | Walks you through package, start date, business details, uploading your ad, confirmation, and payment. |
| **`campaign-report` skill** | Shows status, plays delivered vs. your package, daily plays, and payment status. |

Works in claude.ai (web, desktop, mobile), Cowork, and Claude Code.

## Getting started

Once the plugin is added, say "I want to advertise on CETV". Sign in with your email when Claude asks.

## Data and privacy

The plugin runs nothing on your computer. It adds two skills (instructions for Claude) and one connector to CETV's server, https://mcp.cetvnow.com/mcp, operated by CETV Now. When you use it:

- You sign in to your CETV advertiser account with your email address (Clerk handles sign-in).
- Claude sends the CETV server only what each request needs, such as the package, start date, campaign name, and business name. It doesn't send your conversation, chat history, or files.
- You upload your ad image yourself, through a private, single-use upload link. It is stored in CETV's Amazon S3 storage (cetv-now.s3.us-west-2.amazonaws.com) so it can be shown on CETV screens. Claude doesn't read or send files from your computer.
- Invoices are created by the CETV server through Stripe and emailed to you. You pay on Stripe's payment page in your browser; the plugin never contacts Stripe and Claude never sees your card details.

Details: [documentation](https://mcp.cetvnow.com/docs) · [privacy notice](https://mcp.cetvnow.com/privacy)

## Support

info@cetvnow.com · https://cetvnow.com
