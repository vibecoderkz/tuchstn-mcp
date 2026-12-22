# Tuchstn for your AI assistant

[Tuchstn](https://tuchstn.com) collects AI and IT jobs from around the world. There are two ways to use it from an AI assistant.

| | Tuchstn AI Jobs | Tuchstn Jobs |
|---|---|---|
| What it does | Finds jobs and shows their descriptions | Also prepares a CV and cover letter and fills in application forms |
| Where it runs | Remote connector, works on a phone too | Program on your Windows, Mac or Linux computer |
| Account | Not needed | Not needed to start |
| Price | Free | First 10 applications are free, then $9 a month or $50 a year |

## Tuchstn AI Jobs, the connector

Address: `https://tuchstn.com/jobs-mcp` (Streamable HTTP, no sign-in, read-only).

**Claude.** Open [Customize > Connectors](https://claude.ai/customize/connectors), add a custom connector and paste the address.

**Claude Code**

```
claude mcp add --transport http tuchstn-ai-jobs https://tuchstn.com/jobs-mcp
```

**Other apps that support remote MCP servers**

```json
{
  "mcpServers": {
    "tuchstn-ai-jobs": { "type": "http", "url": "https://tuchstn.com/jobs-mcp" }
  }
}
```

Tools:

- `search_ai_jobs` finds open jobs by role, country, city, field or remote.
- `get_job` returns one job: description, employer and its page on tuchstn.com.

Try:

- Find remote machine learning jobs and compare what they require.
- Which AI engineering jobs are open in the UAE?
- Show remote jobs that use AI in marketing.

## Tuchstn Jobs, the program

It opens a browser on your computer, finds vacancies and fills in applications. It sends an application only after you agree. Your CV, the list of applications and site sign-ins stay on your computer, unless you connect the dashboard on tuchstn.com yourself. The dashboard gets applications, CVs and the profile, but not site passwords.

Install it from [tuchstn.com/job-mcp](https://tuchstn.com/job-mcp), or paste this to an AI assistant that can run commands on your computer:

> Install Tuchstn Jobs on my computer, it finds vacancies and fills in job applications. Do everything yourself by following these instructions: https://tuchstn.com/downloads/setup.md

Many job sites forbid automated applications and can restrict an account. The program sends no more than 30 applications a day.

## About this repository

It holds the connector settings and the instructions. The source code of the server and of the program is not here. The MIT license covers the files in this repository.

[Privacy policy](https://tuchstn.com/privacy) · [Contact](https://tuchstn.com/contact)
