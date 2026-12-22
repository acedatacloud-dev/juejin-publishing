# Publish a reviewed Studio draft to Juejin

<!-- adc-guide-date=2026-12-22 -->

This guide takes a small developer article from draft to submission using Ace Data Cloud Studio. You'll verify publication on Juejin itself: a successful submission does not mean readers can open the article yet.

## Prerequisites

- Access to Studio and a Juejin account you are authorized to publish from.
- Python 3 for the local demo. No paid API call is required for the demo.
- Open [Studio connector settings](https://studio.acedata.cloud/console/connectors?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=juejin_publishing_readme_studio), find Juejin, and follow the built-in account authorization prompts. Verify the connected account before continuing. Keep credentials and session data out of chat, screenshots, and Git.

## 1. Give Studio a tested example

Run this command locally:

```sh
printf '%s\n' '{"service":"docs","ready":true}' | python3 -m json.tool
```

Expected output:

```json
{
    "service": "docs",
    "ready": true
}
```

Open [Studio](https://studio.acedata.cloud/?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=juejin_publishing_readme_studio) and try this prompt, including the command and its output:

> Draft a short Juejin article titled “Pretty-print JSON with Python’s standard library.” Explain the command and include a malformed-JSON example. Note that the command checks JSON syntax but does not validate an application schema. Return Markdown for review; do not publish or submit it yet.

Run any examples the draft adds. Review the title, code fences, and claims before moving on.

## 2. Submit the reviewed draft once

In the same conversation, ask Studio to publish the reviewed draft to Juejin. If you have multiple connected accounts, specify the intended account. Check the destination and final text before confirming publication. Keep the first run manual rather than scheduling it.

## 3. Verify the result on Juejin

Open the destination dashboard and locate the submission by title. If it is under review, record it as submitted, not public. Once the dashboard shows it as public, open the destination URL while signed out and verify that the title and formatted code are visible. Keep that URL as the publication receipt.

| Symptom | What to do |
| --- | --- |
| The connector can't find the account | Reopen connector settings and follow the reconnection prompts; verify the selected account. |
| The request timed out | Check the destination dashboard before trying again so you don't create duplicates. |
| Studio reports submission but the public URL doesn't open | Check the review and visibility state on Juejin; don't treat the Studio response as proof of publication. |
| The article is public but code formatting is wrong | Review the rendered code fences and fix the existing article instead of resubmitting. |

## Source

Ace Data Cloud: [Set Up Ace Data Cloud Connectors for Publishing](https://platform.acedata.cloud/blog/AceDataCloud_connect_to_all?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=juejin_publishing_readme_source_blog). The Studio links above are the official workspace and connector settings used in this walkthrough.
