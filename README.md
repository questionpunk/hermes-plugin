# QuestionPunk for Hermes Agent

[QuestionPunk](https://www.questionpunk.com) is a survey and AI interview platform. With this plugin, Hermes can draft and publish studies in your QuestionPunk account and read the responses and reports. The package holds research skills and the addresses of two hosted MCP servers. It has no code that runs on your computer.

## Install

```sh
hermes plugins install questionpunk/hermes-plugin --no-enable
hermes plugins show questionpunk
hermes plugins enable questionpunk
```

## Sign in

On Hermes 1.0.0 or later, run:

```sh
hermes mcp login questionpunk
```

Hermes doesn't ask for this sign-in by itself. The command opens your browser, where you approve the connection with your own QuestionPunk account. When it prints `Authenticated`, start a new session and ask: “Use QuestionPunk to create a QA draft with one onboarding feedback question, then read it back. Do not publish it.”

On an older version, first add the `questionpunk` server from the plugin's `config-merge.json` under `mcp_servers` in your profile's `config.yaml`. Keep your other settings.

The package also declares `questionpunk-start` (`https://mcp.questionpunk.com/start`), which needs no sign-in. Its one tool, `survey_draft_link`, turns a survey Hermes drafted into a link that opens it in QuestionPunk as a guest draft. The survey text travels in the link, so anyone with the link can read it. The server saves nothing.

## Approvals

`plugin.json` and `config-merge.json` mark the `questionpunk` server `trust: untrusted`, so Hermes asks before it calls a tool there. Hermes 1.0.0 and later also ask for tools that only read. You can allow a tool once, for the session or always. If nobody can answer, as in a scheduled run, Hermes refuses the call. If you've turned approvals off in Hermes, it doesn't ask.

`questionpunk-start` isn't marked, so Hermes calls it without asking. It can't read or change your account.

## Before you install

- **Network:** tool calls go to `app.questionpunk.com` and `mcp.questionpunk.com`.
- **Account:** the `questionpunk` server needs a QuestionPunk account. The free plan includes the connection.
- **Credits:** Hermes can start AI persona tests and AI analysis, which use your credits. Voice interviews and premium AI models in a study you publish use them too.
- **Changes:** the tools can create, copy, edit and publish surveys. They can delete questions, display logic rules and saved skills. If you've connected Notion, they can create or link a database there and send results to it.
- **Credentials:** Hermes stores the sign-in tokens. The package holds no keys and reads no files.
- **Data:** the surveys Hermes writes go to QuestionPunk. What it reads, including respondents' answers, goes to the model you use and stays in Hermes' session history.
- **Tool list:** the servers supply it, so tools can change without a new version of this package.
- **Telemetry:** the package sends none. For each call to `questionpunk`, our server sends PostHog, our analytics provider, your account ID, the tool's name, the outcome and the name of the calling app. It leaves out what was sent and returned.

Don't share one profile or token between people who shouldn't see each other's studies. For setup help and permissions, see the [connection guide](https://mcp.questionpunk.com/docs).

## Connection for this build

MCP endpoint: https://app.questionpunk.com/api/v1

QuestionPunk: https://app.questionpunk.com
