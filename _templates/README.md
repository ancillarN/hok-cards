# House of Khala — Digital Business Cards
## Deployment & Team Management

### Folder Structure
```
hok-cards/
├── jullian.html      ← Jullian's live card
├── TEMPLATE.html     ← Template for new team members
└── README.md         ← This file
```

---

### How to Deploy (Vercel — 2 minutes)

1. Go to vercel.com and sign up with Google/GitHub (free)
2. Click "Add New" → "Project"
3. Choose "Upload" (no Git required)
4. Drag this entire `hok-cards` folder in
5. Click Deploy

You'll get a URL like: `hok-cards.vercel.app`

Each card is then accessible at:
- `hok-cards.vercel.app/jullian` (or /jullian.html)

When the houseofkhala.co.za domain is ready:
- In Vercel, go to Settings → Domains → Add `card.houseofkhala.co.za`
- Update your DNS with the CNAME Vercel gives you
- Cards become: `card.houseofkhala.co.za/jullian`

---

### How to Add a New Team Member

1. Copy `TEMPLATE.html`
2. Rename to `firstname.html` (e.g. `laura.html`)
3. Open in any text editor
4. Find and replace these placeholders:

| Placeholder          | Example                                      |
|---------------------|----------------------------------------------|
| {{FULL_NAME}}        | Laura Moyo                                   |
| {{FIRST_NAME}}       | Laura                                        |
| {{LAST_NAME}}        | Moyo                                         |
| {{JOB_TITLE}}        | Associate Coach, House of Khala              |
| {{SUBTITLE}}         | Leadership Development Specialist            |
| {{PHONE_DISPLAY}}    | +27 82 555 1234                              |
| {{PHONE_INTL}}       | +27825551234                                 |
| {{EMAIL}}            | laura@khalacorp.co.za                        |
| {{LINKEDIN_URL}}     | https://linkedin.com/in/laura-moyo           |
| {{FILE_NAME}}        | Laura_Moyo                                   |
| {{CREDENTIALS_NOTE}} | Leadership Coach | MBA (credentials for vCard)|

5. Credential tags: edit the three `<span class="cred">` tags
   to match this person's qualifications

6. Save the file and redeploy to Vercel:
   - Go to your Vercel project
   - Settings → Deployments → Redeploy
   - Or drag the updated folder again

The new card is instantly live.

---

### Notes

- The logo PNG is embedded as base64 in every card (no external
  image dependency). If the logo changes, you'll need to re-embed.
- The QR code encodes the full vCard, so scanning it on any phone
  saves the contact directly. Error correction is set to H (30%)
  to allow the logo overlay in the centre.
- On mobile, the Share button uses the native OS share sheet.
  On desktop, it opens a copy overlay.
- Each card is a single self-contained HTML file. No server, no
  database, no API. Works offline once loaded.
