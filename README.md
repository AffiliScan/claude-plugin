# AffiliScan for Claude

AffiliScan checks the Amazon and Walmart affiliate links in your YouTube video descriptions and tells you which ones are broken, out of stock or redirected. This plugin connects Claude to your AffiliScan account, so you can ask in plain words which links need fixing, look at the links in one video, see your scheduled scans, and scan a video right from the chat.

## What it includes

- **AffiliScan connector** (`https://www.affiliscan.app/mcp`): six tools: `links_to_fix`, `video_links`, `scan_video`, `find_replacement`, `account_overview` and `scheduled_scans`.
- **check-links skill**: teaches Claude to put broken links first, group them by video, explain problems simply, and respect your plan's scan limits.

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

When you ask a question, Claude calls AffiliScan with your own sign-in. AffiliScan returns only your own results: links, their status, video titles and scheduled scans. Starting a scan sends the YouTube video ID you give. AffiliScan never sees your chats, your password, or your YouTube or Amazon accounts. AffiliScan records which tool was used and when, for 90 days, for security. Privacy policy: https://www.affiliscan.app/privacy

## Support

https://www.affiliscan.app/contact
