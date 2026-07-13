# Auto Post Agent

> An n8n workflow that automates content posting to social platforms using AI-generated captions and scheduling.

---

## Overview

This workflow accepts content (images, text, links), generates platform-appropriate captions via an AI node, and posts automatically to configured channels (e.g., Instagram, Twitter/X, Facebook) or saves drafts for review.

---

## Quick Start

1. Import `Auto Post Agent.json` into n8n (Workflow → Import).
2. Configure credentials:
   - Add your AI provider credential (e.g. `OpenAI`) in n8n Credentials and set the API key.
   - Add any social media API credentials or webhook endpoints required for posting.
3. Configure the input source (file upload, webhook, or CSV batch).
4. Adjust the AI caption prompt templates and scheduling node settings.
5. Run a test with a sample post and verify delivery to a test account.

---

## Configuration Notes

- Caption prompts: set tone, hashtags, and max length per platform.
- Image handling: ensure media is accessible to the posting node (public URL or binary in n8n).
- Scheduling: use the `Cron` or `Delay` nodes to control post timing.

---

## Example

Input: image + short description "Product launch tomorrow"

AI Output (example caption): "Launching our new product tomorrow 🚀 — join us at 10 AM! #ProductLaunch #NewRelease"

---

## Troubleshooting

- Posting fails: check platform API credentials and permissions.
- Media not uploaded: ensure binary fields are mapped and URLs are reachable.
- Captions too long: adjust prompt or truncate by platform rules.

---

## Privacy & Permissions

Confirm you have permission to post content on the connected accounts and avoid posting private or copyrighted media without consent.

---

## Future Enhancements

- Platform-specific templates and rate-limit handling
- Auto-resizing and image optimization
- Approval workflow with review UI

---

## Files

```
.
├── Auto Post Agent.json
└── README.md
```

---

## Author

**Asifa Arooj**  
GitHub: https://github.com/asifaarooj81-rgb
