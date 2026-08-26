# Marketing Skills Setup Guide

This project includes **Cory Haynes' Marketing Skills** for Claude Code — a collection of 60+ AI-powered marketing skills covering CRO, copywriting, SEO, analytics, and more.

## Installation

### Quick Install (Recommended)

Run this command in your terminal from the project root:

```bash
npx skills add coreyhaines31/marketingskills
```

The CLI will automatically detect Claude Code and install skills to `.agents/skills/`.

### Install Specific Skills Only

If you only want certain skills:

```bash
npx skills add coreyhaines31/marketingskills --skill cro copywriting seo-audit analytics
```

### List Available Skills

```bash
npx skills add coreyhaines31/marketingskills --list
```

## Available Skills (60+)

### 🎯 Conversion Optimization
- `cro` - Landing pages, forms, and signup flows
- `signup` - Registration and account creation
- `onboarding` - Post-signup user activation
- `popups` - Modals, overlays, and banners
- `paywalls` - In-app upgrade moments

### ✍️ Content & Copywriting
- `copywriting` - Marketing page copy
- `copy-editing` - Edit and improve existing copy
- `cold-email` - B2B cold outreach emails
- `emails` - Automated email flows and sequences
- `social` - Social media content creation
- `image` - AI image generation and optimization

### 🔍 SEO & Discovery
- `seo-audit` - Technical and on-page SEO audits
- `ai-seo` - Optimize for AI search engines (AEO, LLM citations)
- `programmatic-seo` - Generate pages at scale
- `site-architecture` - URL structure and navigation
- `competitors` - Competitor comparison pages
- `schema` - Structured data and markup

### 💰 Paid Advertising
- `ads` - Google, Meta, LinkedIn ad campaigns
- `ad-creative` - Bulk ad creative generation
- `social` - Social media scheduling

### 📊 Measurement & Testing
- `analytics` - Event tracking setup and audits
- `ab-testing` - A/B test design and experiments
- `attribution` - Track which marketing drives revenue

### 🚀 Growth & Retention
- `referrals` - Referral and affiliate programs
- `churn-prevention` - Cancel flows and save offers
- `free-tools` - Marketing tools and calculators
- `co-marketing` - Partner identification and campaigns
- `community-marketing` - Build online communities

### 💼 Sales & RevOps
- `revops` - Lead lifecycle and pipeline management
- `sales-enablement` - Sales decks and collateral
- `pricing` - Pricing strategy and packaging
- `launch` - Product launches and announcements

### 🧠 Strategy & Psychology
- `marketing-ideas` - 140+ SaaS marketing ideas
- `marketing-psychology` - Behavioral science and mental models
- `marketing-plan` - Comprehensive marketing strategy
- `product-marketing` - Product positioning and messaging

## Usage

Once installed, just ask Claude Code:

```
"Help me optimize this landing page for conversions"
→ Uses /cro skill

"Write compelling homepage copy for my SaaS"
→ Uses /copywriting skill

"Audit our site's SEO"
→ Uses /seo-audit skill

"Set up GA4 tracking for key events"
→ Uses /analytics skill

"Create a referral program strategy"
→ Uses /referrals skill
```

Or invoke skills directly:
```
/cro
/copywriting
/seo-audit
/analytics
```

## Directory Structure

After installation, your project will look like:

```
marketing-project/
├── .agents/
│   └── skills/
│       ├── cro/
│       ├── copywriting/
│       ├── seo-audit/
│       ├── analytics/
│       └── ... (other skills)
├── .claude/
│   └── skills/
├── SKILLS_SETUP.md (this file)
└── README.md
```

## Product Marketing Context

Many skills reference a **product-marketing.md** file for context about your product. After installation, create this file:

```bash
mkdir -p .agents
touch .agents/product-marketing.md
```

Add your product details:

```markdown
# Product Marketing Context

## Product Overview
[Your product name and description]

## Target Audience
[Who you're building for]

## Key Differentiators
[What makes your product unique]

## Positioning Statement
[Your core positioning]

## Value Proposition
[Primary benefits]
```

Skills will automatically reference this when working on marketing tasks.

## Updating Skills

To update to the latest version:

```bash
npx skills add coreyhaines31/marketingskills --force
```

## Support & Contributing

- **Repository:** https://github.com/coreyhaines31/marketingskills
- **Issues:** https://github.com/coreyhaines31/marketingskills/issues
- **Contributing:** PRs welcome at the main repo

## License

Marketing Skills by Cory Haynes are MIT Licensed — use freely in your projects.

---

**Ready to use your marketing skills!** 🚀 Start by running the installation command above.
