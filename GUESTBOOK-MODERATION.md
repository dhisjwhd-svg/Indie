# LIKHA guestbook moderation

The public website only renders entries in `guestbook.json` with `"approved": true`. New submissions are GitHub Issues and are never automatically copied to the public guestbook.

## Review a submission

1. Open the repository's [Guestbook issues](https://github.com/dhisjwhd-svg/Indie/issues?q=is%3Aissue+is%3Aopen+%5BGuestbook%5D).
2. Read the nickname and message. Reject spam, harassment, hate, threats, personal information, links, impersonation, or anything you do not want associated with LIKHA.
3. For an acceptable note, copy its nickname and message into `guestbook.json` using this format:

   ```json
   [
     {
       "name": "Nickname",
       "message": "A friendly message.",
       "approved": true
     }
   ]
   ```

4. Commit the JSON change. The note appears on the website after GitHub Pages deploys.
5. Close the issue after approval. For rejected notes, close the issue without copying anything into the JSON. Delete the issue if it contains sensitive or harmful content.

## Security and limitations

- The site never receives or stores visitor submissions directly. It uses GitHub's issue creation page, so visitors need a GitHub account and submissions are visible in this repository's public issue queue.
- GitHub handles account sign-in and its own abuse controls. The owner still reviews every message; there is no automatic publication.
- Do not put tokens, passwords, private contact information, or moderation credentials in website code.
- This is a lightweight GitHub-native moderation workflow, not a private inbox. If a private queue, anonymous submissions, CAPTCHA, or stronger rate limiting is required, the next step is a server-side service (for example, a Cloudflare Worker with a database or a managed comments provider). That requires separate account/service configuration and secrets and cannot be securely provisioned from static GitHub Pages alone.
- The guestbook is for messages, not star ratings or product reviews.
