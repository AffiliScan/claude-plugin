# AffiliScan for Claude

AffiliScan checks the Amazon and Walmart affiliate links in your YouTube video descriptions and tells you which ones are broken, out of stock or redirected. This plugin connects Claude to your AffiliScan account, so you can ask in plain words which links need fixing, scan a video, find a replacement product, see where in the US an out-of-stock product can still be bought, and look at your scan history, analytics, prices and restock alerts, right from the chat. Claude knows your plan and its limits, and asks before using them.

## What it includes

- **AffiliScan connector** (`https://www.affiliscan.app/mcp`): 14 tools: `links_to_fix`, `video_links`, `scan_video`, `find_replacement`, `account_overview`, `scheduled_scans`, `where_sold_products`, `where_sold_check`, `where_sold_zip`, `availability_history`, `scan_history`, `analytics`, `product_watch` and `restock_alerts`.
- **check-links skill**: teaches Claude to put broken links first, group them by video, explain problems simply, check your plan first, and ask before anything that uses it.

## How to use it

1. Install the plugin (Claude Code):
   ```
   claude plugin marketplace add AffiliScan/claude-plugin
   claude plugin install affiliscan@affiliscan
   ```
   (Inside Claude Code you can type the same commands with `/plugin` instead of `claude plugin`.)
2. Type `/mcp`, choose **affiliscan**, sign in to AffiliScan and click **Allow**.
3. Ask: "Which of my affiliate links need fixing?"

You need an AffiliScan account (free plan works). Full guide: https://www.affiliscan.app/mcp/documentation

## What data it sends

When you ask a question, Claude calls AffiliScan with your own sign-in. AffiliScan returns only your own results: links and their status, video titles, scheduled scans, scan history, analytics, prices and ratings, restock alerts and where your products are sold, plus your plan and its limits. Starting a scan sends the YouTube video ID you give; a stock check or replacement search sends the link you choose, and a ZIP check also sends the ZIP code you give. AffiliScan never sees your chats, your password, or your YouTube or Amazon accounts. AffiliScan records which tool was used and when, for 90 days, for security. Privacy policy: https://www.affiliscan.app/privacy

## Support

https://www.affiliscan.app/contact
