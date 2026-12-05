# i-dont-like

## Custom Pihole Blacklist

This repository hosts custom lists of domains that I choose to block using **Pihole**.

The lists are maintained primarily to enhance my privacy, block specific tracking/telemetry, and remove domains that serve content I find undesirable or distracting.

## Lists

| List | Description | Raw URL |
| --- | --- | --- |
| `domains.txt` | Companies I no longer want any digital interactions with | `https://raw.githubusercontent.com/marc-se/i-dont-like/main/domains.txt` |
| `subscription-traps.txt` | Known subscription trap domains (Margot Brands Ltd.) | `https://raw.githubusercontent.com/marc-se/i-dont-like/main/subscription-traps.txt` |

## Usage

To use these lists in your Pihole installation, follow these steps:

1. Navigate to your **Pihole admin interface**.
2. Go to the **"Manage Lists"** section (often found under _Lists_).
3. Add the raw URL of the list(s) you want from the table above.
4. Click **"Add Blocklist"** and then update your gravity list for the changes to take effect. (via **Tools** > **Update Gravity** > **Update**)

## Format

The lists use **Adblock-style syntax**, one entry per line:

```
||example.com^
```

Each entry blocks the domain **and all of its subdomains** (e.g. `www.example.com`, `shop.example.com`). Lines starting with `#` are comments.

> **Note:** Subdomain blocking requires **Pi-hole v6** or newer. Pi-hole v5 only blocks the exact domain listed. The lists are also compatible with AdGuard Home and uBlock Origin, but not with plain `/etc/hosts` files.
