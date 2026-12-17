# B2B Enrich Search — agent skills


The skills follow the [agentskills.io](https://agentskills.io/specification) standard, the same one [apify/agent-skills](https://github.com/apify/agent-skills) and [apify/awesome-skills](https://github.com/apify/awesome-skills) use

## Install

For other agents (Codex, Cursor, Gemini CLI and any agent that reads agentskills.io skills):

```bash
npx skills add keyvwin/skills
```

In Claude Code:

```
/plugin marketplace add keyvwin/skills
/plugin install apify-b2b-contact-enrichment@b2bsearch-skills
/plugin install apify-new-hires-signal@b2bsearch-skills
```

You need an [Apify account](https://apify.com/b2bsearch) and either `apify login` or an `APIFY_TOKEN` in the environment. New Apify accounts come with free monthly credit

## Skills

| Skill | What it does |
|-------|--------------|
| [apify-b2b-contact-enrichment](skills/apify-b2b-contact-enrichment/SKILL.md) | Routes an enrichment or prospecting request to one Actor per conversion: LinkedIn URL → email, phone or full profile; email → person, employer or LinkedIn URL; company domain → decision makers or employees; filters → people or leads with phones; Sales Navigator URL → people; role → companies hiring now; CSV → enriched rows. States the cost before the run and reports found / not found with reasons. |
| [apify-icp-people-list](skills/apify-icp-people-list/SKILL.md) | Turns a description of an audience (title, seniority, country, industry, employer size, former employer) into a sized segment and a list: free count and market breakdown first, people rows second, leads with an email last. |
| [apify-new-hires-signal](skills/apify-new-hires-signal/SKILL.md) | Who recently joined named companies and where they came from: new title, start month, previous employer and title, LinkedIn URL. A job-change signal for an account list, by company domain. |
| [apify-company-email-format](skills/apify-company-email-format/SKILL.md) | The work email convention of a company (first.last@, flast@ …) worked out from the work addresses on record for its leaders, with how many addresses confirm it; for a named person, ranked address candidates with an optional deliverability check. The step before guessing an address from a name. |
| [apify-lookalike-accounts](skills/apify-lookalike-accounts/SKILL.md) | From a few example companies to similar companies (industry, country, size, with explicit `matchedOn`) and, when asked, the decision makers at each. |

## What you can ask

- "Here are 200 LinkedIn profile URLs. Get me an email for each one, and a phone number where there is one."
- "I have 5,000 Gmail signups. Which companies do these people work at and what are their job titles?"
- "Find the founders, C-level and VPs at these 40 company domains."
- "Find CTOs at fintech companies with 50-500 employees in Germany. How many are there? Give me the first 100 with emails."
- "500 heads of marketing at UK software companies with 50-200 people, with emails, for my outreach tool. Skip everyone I got last week."
- "Who joined these 40 target accounts since April, and which of them came from one of our customers?"
- "What email format does n26.com use? Check all 300 domains on my list."
- "Find 50 companies like each of our 10 best customers, then the founders and VPs of Sales at them."
- "Which companies in Germany are hiring SDRs right now? Add their heads of sales."
- "Here is my Sales Navigator search URL. Give me those people with emails."

## How it is priced

Every Actor is pay per result: you pay for a row that carries what you asked for, and a miss is free. Per 1,000 results on 2026-12-09, on the Free and Starter plans (Scale and Business and up pay less): a people-search row $2, a job posting $1.60, a company row $2, a roster row $2.25, a full profile $3.20, an email found from a profile URL $10, a work email from a name $8, a verified mobile $18. A lead with an email is $3 on the Free Apify plan, $2.50 on Starter, $2 on Scale, $1.50 on Business and up. A decision maker is $3.20, plus $4.80 on Free and Starter, $4.30 on Scale, $3.80 on Business and up when delivered with an email. Every run adds $0.0002. The Pricing tab of each Actor is the authority. Found the same data cheaper elsewhere on Apify? Open an issue on the Actor and we will match the price

### Free Apify plan

On the Free Apify plan each Actor gives an account 500 rows a month (found rows and misses alike) and up to 100 rows per run; `people-database-search`, `b2b-leads-finder`, `b2b-leads-with-phones` and `sales-navigator-search` return up to 25 rows per run when started through the API, which includes an agent, the MCP server and n8n. Counts and previews stay free. Any paid Apify plan lifts these limits

## Use without a skill

Every Actor is also a tool on the Apify MCP server:

```
https://mcp.apify.com?tools=b2bsearch/people-database-search,b2bsearch/profile-lookup,b2bsearch/linkedin-email-finder
```

The full list with inputs, outputs and prices is in the [Actor index](skills/apify-b2b-contact-enrichment/references/actor-index.md)

## Disclosure

The skills in this repository route to Actors built by the same author. No affiliate or referral parameters are used

<!-- actor-links:start -->
## Data sources, legal basis and removal

**Sources.** Rows come from a licensed company and professional-profile database built from public professional profiles, public company pages, company websites, public job posts and public funding announcements. Email addresses are built from the company's own email format and our address records, and work emails can be checked against the company's mail server; phone numbers come from our address records

**Legal basis.** Business contact data is processed on the basis of legitimate interests (GDPR and UK GDPR Article 6(1)(f)) for business-to-business contact about a person's role. You need your own lawful basis for what you do with the results, and you must honour every opt-out you receive

**Removal.** To have a person's data removed, open an issue on any [b2bsearch Actor](https://apify.com/b2bsearch) with only the profile link or the work email, or write to support@sputnik.io. The record is removed from every b2bsearch listing

## Guides

Step-by-step guides with prompts and inputs to copy: [B2B lead generation guide](https://blog.sputnik.io/b2b-lead-generation-guide). It links every guide by task: lead lists, work emails, CRM enrichment for HubSpot, Salesforce and Attio, n8n workflows, and Claude Code sessions

## Apify Actors used here

- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [LinkedIn Profile Scraper](https://apify.com/b2bsearch/profile-lookup)
- [LinkedIn Email Finder](https://apify.com/b2bsearch/linkedin-email-finder)
<!-- actor-links:end -->

## Feedback

Open an [issue](https://github.com/keyvwin/skills/issues) here, or on the Issues tab of the Actor on Apify

## License

[MIT](LICENSE)
