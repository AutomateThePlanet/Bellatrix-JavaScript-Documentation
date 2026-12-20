---
layout: default
title:  "Use with AI Agents"
excerpt: "Ask your AI coding agent for BELLATRIX TypeScript web tests. Set it up once with the BELLATRIX Agent CLI."
date:   2026-10-27 06:50:17 +0200
permalink: /use-with-ai-agents/
anchors:
  overview: Overview
  install-the-cli: Install the CLI
  set-up-your-agent: Set Up Your Agent
  set-up-the-npm-project: Set Up the npm Project
  ask-your-agent: Ask Your Agent
  learn-more: Learn More
---
Overview
--------
With the **BELLATRIX Agent**, you describe a test in plain language and your AI coding agent (Claude Code, GitHub Copilot, Cursor or another agent) writes the BELLATRIX TypeScript test, runs each step in a live browser and resolves stable locators. You talk to the agent; the agent uses the `bellatrix` CLI, so you never need to call it yourself.

TypeScript covers **web**. For desktop and mobile apps, use the C# or Java version of BELLATRIX.

The full guide is at [bellatrix.solutions/agent](https://bellatrix.solutions/agent/). This page is the short version for TypeScript; see also [Java and TypeScript](https://bellatrix.solutions/agent/languages/).

Install the CLI
---------------
Once per machine. The CLI is a .NET tool, so you need the .NET SDK 10 or later even for TypeScript projects. It is the [Bellatrix.Cli](https://www.nuget.org/packages/Bellatrix.Cli) package on NuGet:
```bash
dotnet tool install -g Bellatrix.Cli
bellatrix --version
```
The last command prints the version, for example `{"version":"3.3.0"}`. For web, the CLI starts and stops a local browser driver itself. Details and updates: [Install and update](https://bellatrix.solutions/agent/install/).

Set Up Your Agent
-----------------
In the root of your test repository, run:
```bash
bellatrix init --agent claude --language typescript --domains web
```
Replace `claude` with your agent. `init` writes the BELLATRIX skills and helper agents into your repository, in your agent's own layout. Supported agents: [Support matrix](https://bellatrix.solutions/agent/support-matrix/). All options: [Set up your agent](https://bellatrix.solutions/agent/init/).

Set Up the npm Project
----------------------
The skills target `@bellatrix/web`. It is not on npm yet. Reference a BELLATRIX-JavaScript checkout with `file:` dependencies:
```json
"devDependencies": {
  "@bellatrix/core": "file:../BELLATRIX-JavaScript/@bellatrix/core",
  "@bellatrix/web": "file:../BELLATRIX-JavaScript/@bellatrix/web",
  "@bellatrix/extras-web": "file:../BELLATRIX-JavaScript/@bellatrix/extras/web"
}
```
and add this line to `.npmrc`, so npm copies the packages instead of linking them:
```ini
install-links=true
```

Ask Your Agent
--------------
Then ask your agent, for example:
```prompt
Write a BELLATRIX test for the login page: sign in with a valid user and check the account name.
```
```prompt
Automate TC-2001.
```
```prompt
Open the login page first and show me the locators you found.
```

See [Automate a test case](https://bellatrix.solutions/agent/automate-test-case/) for how to write the test case and what the agent does with it.

Learn More
----------
- [BELLATRIX Agent documentation](https://bellatrix.solutions/agent/): workflow, web guide, CLI reference, known limits.
- [Release notes](https://bellatrix.solutions/roadmap/) and the [Agent changelog](https://bellatrix.solutions/agent/changelog/).
- The CLI and the skill templates are open source: [BELLATRIX-Agent on GitHub](https://github.com/AutomateThePlanet/BELLATRIX-Agent).
