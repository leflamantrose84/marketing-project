# Blog drafts

Three launch posts, written as publish-ready drafts. Each is Markdown with YAML
front matter and `status: draft`.

| File | Topic | Suggested slug |
| --- | --- | --- |
| `2026-08-30-loyalty-app-launch.md` | Loyalty app launch | `/blog/loyalty-app-launch` |
| `2026-08-30-new-french-menu-items.md` | New French menu items | `/blog/new-french-menu-items` |
| `2026-08-30-free-delivery-dubai-creek-harbour.md` | Free delivery in Dubai Creek Harbour | `/blog/free-delivery-dubai-creek-harbour` |

The three posts cross-link to each other using those slugs. If you publish under
different URLs, update the links in all three files.

## Placeholders to fill before publishing

Every placeholder uses `{{DOUBLE_BRACE}}` form so you can find them all with:

```bash
grep -rno '{{[A-Z_0-9]*}}' content/blog | sort -u
```

| Placeholder | What it needs |
| --- | --- |
| `{{APP_NAME}}` | The loyalty app's public name |
| `{{POINTS_PER_AED}}` | Points earned per AED 1 spent |
| `{{TIER_1_POINTS}}` … `{{TIER_4_POINTS}}` | Points needed for each reward tier |
| `{{WELCOME_POINTS}}` | Sign-up bonus points |
| `{{IOS_LINK}}` / `{{ANDROID_LINK}}` | App Store and Google Play URLs |
| `{{BRAISE_HOURS}}` | Hours the boeuf bourguignon braises |
| `{{MENU_LAUNCH_DATE}}` | Date the new dishes go live |
| `{{BOOKING_LINK}}` / `{{ORDER_LINK}}` | Reservation and online-order URLs |
| `{{MINIMUM_ORDER}}` | Minimum order value for free delivery |
| `{{DELIVERY_TIME}}` | Typical delivery window in minutes |
| `{{DELIVERY_HOURS}}` | Daily delivery hours |
| `{{GROUP_ORDER_SIZE}}` | Threshold for pre-arranged group orders |
| `{{OTHER_AREAS}}` | Other areas served at standard delivery rates |

## Also needed

- **Hero images** — each post references `/images/blog/...`. Nothing has been
  created for these.
- **Menu accuracy check** — the six dishes and their descriptions are written from
  standard French preparations. Have the kitchen confirm each one matches what is
  actually being served before this goes out.
- **Delivery coverage check** — the Creek Harbour building list should be verified
  against the courier's actual boundary.
- **Offer terms** — the delivery post carries a short terms line; confirm it
  matches what legal/ops are comfortable with.
