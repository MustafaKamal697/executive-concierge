<p align="center"><img src="docs/optimhire-mark.png" alt="OptimHire" width="96" height="96"></p>

<h1 align="center">OptimHire Executive Concierge</h1>

<p align="center">Live jobs at your level, and the people who decide on them.</p>

<p align="center"><a href="https://glama.ai/mcp/connectors/com.optimhireconcierge/executive-concierge"><img src="https://glama.ai/mcp/connectors/com.optimhireconcierge/executive-concierge/badges/score.svg" alt="OptimHire Executive Concierge MCP connector on Glama"></a></p>

<p align="center">
  <a href="https://optimhireconcierge.com">Website</a> ·
  <a href="https://optimhireconcierge.com/claude">Claude connector</a> ·
  <a href="https://optimhireconcierge.com/privacy">Privacy</a> ·
  <a href="https://optimhireconcierge.com/terms">Terms</a>
</p>

<!-- The non-breaking spaces (&nbsp;) below decide where each line wraps on a phone. Keep them when editing. -->

<p align="center">
<strong>Senior roles are not won on a job&nbsp;board.</strong><br>
They are won by reaching the people who make the&nbsp;hire.
</p>

<p align="center">
Paste your résumé. Say the role and where you can&nbsp;work.<br>
In about three minutes you get up to <strong>5&nbsp;live, verified postings</strong> at your level,<br>
and up to <strong>5&nbsp;people likely involved in hiring</strong> for the strongest&nbsp;one.
</p>

<p align="center">
Job boards show you every posting.<br>
<strong>The Concierge shows you the few worth your week, and who to&nbsp;talk&nbsp;to.</strong>
</p>

<p align="center"><a href="#your-turn">Try it on your own résumé&nbsp;↓</a> · <a href="#how-it-works">See how it works&nbsp;↓</a></p>

<br>

## Your turn

One free preview per email. No account to create and no password.

**On the web:** open [optimhireconcierge.com](https://optimhireconcierge.com), answer four quick questions and upload your résumé.

**In Claude:** add the connector, then ask in plain language.

```text
https://optimhireconcierge.com/mcp
```

> Here is my résumé. Find me live Senior Data Engineer roles in the United States, remote.

<p align="center"><sub>Nothing is sent to employers. You decide what to do with the results.</sub></p>

## What the Concierge does for you

Paste a résumé. It tells you where to spend the week.

- **Is it real?** Every posting shown is one we opened and checked is live. If fewer than five pass, you see fewer, not weaker ones.
- **Is it my level?** Roles are matched to the seniority in your résumé, not just to keywords.
- **Why this one?** Each job comes with a short reason it fits you.
- **Who decides?** For the strongest job, it names up to five people likely involved in the hire: the reporting manager, a senior leader, a peer, HR and talent acquisition, with titles and public LinkedIn profiles.
- **What does it pay?** Salary is shown when the posting publishes it.
- **Can I come back to it?** The preview is saved. Reopen it later with its preview id and the same email.

## What the Concierge will not do

- **Apply for you.** It never submits an application.
- **Contact an employer.** Nothing is sent to anyone on your behalf.
- **Hand out email addresses.** The connector returns names, titles and public LinkedIn profiles only.
- **Pad the list.** Postings that cannot be opened and checked are left out.
- **Claim certainty it does not have.** Who is involved in a hire is OptimHire's assessment, not a confirmed fact. Check before you reach out.

## Features

| Feature | Description |
| --- | --- |
| **Verified live jobs** | Up to 5 postings at your level: company, title, location, work model, salary when published, and why it fits. A link to the live posting for the main job |
| **People who hire** | Up to 5 people at the main job's company, each with name, title, likely role in the hire and public LinkedIn profile |
| **Résumé-led matching** | Your résumé sets the level and the fit. The role and location you type set the target |
| **Work model** | Remote, Hybrid, On-site or Any |
| **Saved previews** | Results are kept so you can reopen them. Change the target location while no job has been found yet |
| **Delete on request** | One request removes your saved previews, the résumé details and the results |
| **Claude connector** | Three tools over the Model Context Protocol, with OAuth 2.1 sign-in and no password |

<a id="how-it-works"></a>

## How it works

```mermaid
flowchart LR
    A[Your résumé<br>role and location] --> B[Résumé read<br>level and strengths]
    B --> C[Search live postings]
    C --> D{Open and check<br>each posting}
    D -->|passes| E[Up to 5 verified jobs]
    D -->|fails| X[Left out]
    E --> F[Strongest job]
    F --> G[Up to 5 people<br>likely involved in the hire]
```

A full preview usually takes about 2–3 minutes. The search runs in steps, so in Claude you may see it check back a few times before the preview is complete.

## Quick start in Claude

1. In Claude, open **Customize → Connectors**, choose **Add custom connector** and enter:

   ```text
   https://optimhireconcierge.com/mcp
   ```

2. Click **Connect**. The sign-in page shows which app is asking and where you will return. Enter your name and email and tick the 18+ and Terms box.
3. Paste your résumé and ask for the role and location you want.

On Team or Enterprise plans, an Owner first adds it under **Organization settings → Connectors**. You stay signed in for up to 90 days.

Full guide: [optimhireconcierge.com/claude](https://optimhireconcierge.com/claude)

## Usage

### Things to ask

| You say | What happens |
| --- | --- |
| "Here is my résumé. Find me live Senior Data Engineer roles in the United States, remote." | Starts your preview and runs the search |
| "Run my OptimHire preview for VP of Sales in Texas, United States, hybrid. My résumé is below." | Same, with a state and a work model |
| "Check my OptimHire preview again." | Continues a search that is still running |
| "Show me the results of my OptimHire preview again." | Shows the saved results |
| "Delete my OptimHire preview data." | Removes the previews saved under your current sign-in |

### Tools

| Tool | What it does |
| --- | --- |
| `start_job_search_preview` | Reads your pasted résumé text and starts the search. One free preview per email |
| `get_job_search_preview` | Continues the search for up to about 45 seconds per call and returns the results so far. Reopens an earlier preview when given its `preview_id` and the same email |
| `delete_my_preview_data` | Deletes the previews saved under your current sign-in, with the résumé details and results. Cannot be undone |

### Locations

- A country: `United States`, `India`, `United Kingdom`
- For on-site or hybrid work, a full US state name and country: `Texas, United States`
- Or a city and country: `London, United Kingdom`

Regions such as "Europe" or "anywhere" are not accepted.

## Your data

- Claude sends the tools only what they need: your search details and the résumé text you paste. We do not receive or store your Claude conversations.
- Your résumé text is sent to OpenAI to be read, with storage turned off. Under its API terms OpenAI may keep API data for up to 30 days to check for abuse.
- We keep the details read from your résumé and a short assessment, not the text you pasted.
- To delete your data, ask Claude to delete your OptimHire preview data, use **Delete my data** on the website, or email us. Disconnecting the connector does not delete it.

Details: [Privacy Policy](https://optimhireconcierge.com/privacy) · [Terms of Use](https://optimhireconcierge.com/terms) · [security.txt](https://optimhireconcierge.com/.well-known/security.txt)

## Technical details

| Item | Value |
| --- | --- |
| Registry name | `com.optimhireconcierge/executive-concierge` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=optimhireconcierge)) |
| Server URL | `https://optimhireconcierge.com/mcp` |
| Transport | Streamable HTTP, JSON responses |
| Sign-in | OAuth 2.1, authorization code with PKCE, dynamic client registration |
| Tokens | Encrypted. Access tokens last 1 hour; refresh tokens rotate on every use |
| Metadata | `/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource` |

## FAQ

**What is the Executive Concierge?**
A job-search preview from OptimHire. It reads your résumé, finds live postings at your level that it has opened and checked, and names the people likely involved in hiring for the strongest one.

**Is it free?**
The preview is free, once per email address. OptimHire also offers a paid Executive Concierge service; you do not need it to run the preview.

**Does it apply to jobs for me?**
No. It finds and checks; you decide and act. Nothing is submitted or sent on your behalf.

**Why did I get fewer than five jobs?**
Only postings that pass the live check at your level are shown. Fewer strong matches beat a padded list.

**It says my free preview is already used.**
Each email gets one. If you started it in an earlier Claude chat, ask Claude to reopen it with the preview id from that chat, signed in with the same email. Otherwise, email us.

**It says it is still searching.**
The search runs in steps. Ask Claude to check again. Results found so far are saved.

**Which countries does it cover?**
It is built and tested mainly for the United States and India. Other countries are accepted but less proven.

**Is this open source?**
No. The Concierge is a hosted service. This repository holds its public documentation.

## About OptimHire

OptimHire is a recruiting company in San Francisco (My Remote Developers Inc., doing business as OptimHire, 548 Market St PMB 60080, San Francisco, CA 94104, USA).

## Disclaimer

1. **Results are a starting point, not a guarantee.** A posting can close after we check it. Confirm it is still open before you act.
2. **People are an assessment.** Who is involved in a hire is OptimHire's judgement from public information, not a confirmed fact.
3. **No outcome is promised.** The preview does not guarantee interviews or offers.

See the [Terms of Use](https://optimhireconcierge.com/terms) for the full text.

## Let's connect

[![Website](https://img.shields.io/badge/optimhireconcierge.com-000?style=for-the-badge&logo=safari&logoColor=white)](https://optimhireconcierge.com)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mustafa@optimhire.com)
[![Book a call](https://img.shields.io/badge/Book_a_call-006BFF?style=for-the-badge&logo=calendly&logoColor=white)](https://calendly.com/mustafa-akmn/executiveconcierge)

<p align="center"><sub>© 2026 OptimHire · San Francisco, California</sub></p>
