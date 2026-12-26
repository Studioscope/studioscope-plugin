# Studioscope plugin

Connects your AI assistant to [Studioscope](https://studioscope.app), the studio management app for creative studios, and adds skills for review status, scheduling from notes and drafting scopes.

## What it does

- **Connector** (`.mcp.json`): the Studioscope MCP server at `https://studioscope.app/api/mcp`. You sign in with your Studioscope account the first time; it then acts as you, in the studios you belong to. It can list projects and read deliverable approval status, review feedback and schedules. Staff can send file versions to a project's clients, who can then open them and are emailed, and can add milestones, events and tasks, which can email or notify people on the project. Studio admins can also read the rate card, draft and revise scopes, check signing status, look up client contact details, create projects and change a project's title or deadline. Clients can ask the studio for changes on a deliverable. It has no tool to send a scope, approve work, change a project's status or delete projects, files or schedule items. Before sending or changing anything, the connector tells the assistant to show you a preview or the details and ask; your app and its permission settings decide whether it does.
- **Skill** `studioscope-review-status`: answers "what's waiting on the client?" by combining approval status and open feedback into a short update.
- **Skill** `studioscope-schedule-from-notes`: turns an email or call notes into milestones, shoot days, calls and tasks, after you confirm the plan.
- **Skill** `studioscope-scope-from-notes`: drafts a scope from meeting notes, priced from your rate card, for you to review and send in Studioscope.

## Data

The connector sends requests to Studioscope under your own account and permissions, and Studioscope returns the data asked for to your AI app, whose provider handles it under its own terms. That data can include client names, comments and, for studio admins, client email addresses. Files you send to clients and the emails about them go to those clients. Clients and team members see only the projects they are assigned to. See the [privacy policy](https://studioscope.app/privacy).

## Install

- Claude Code: `claude plugin marketplace add studioscope/studioscope-plugin`, then `claude plugin install studioscope@studioscope`
- Other agents (skills only): `npx skills add studioscope/studioscope-plugin`
