<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bellwire-header-dark-1600.png">
  <img alt="Bellwire" src="assets/bellwire-header-light-1600.png">
</picture>

**Bellwire** is a self-hosted notification hub. One installation serves many
apps. An app's backend says who should hear what and when; Bellwire decides how:
devices, languages, queues, retries, Apple and Google.

<img alt="Your backend makes one call to Bellwire. Bellwire finds the four devices that follow the topic and writes the message once in Arabic and once in English. Apple and Google deliver it, and each person sees it in their own language." src="assets/bellwire-how-a-send-travels.gif" width="100%">

**Status:** Bellwire sends push through Apple APNs and Google FCM today, with
send rules per service, Arabic plurals and glossaries, webhooks, a command line
and an MCP server for agents. The web console is designed but not built yet,
and push is the only channel.

## Why we built Bellwire

- **For our own mobile apps first.** Native iPhone and Android apps whose
  users read Arabic and English.
- **Arabic first.** Wording supports all six Arabic plural forms, and a
  template with a broken plural is refused when it is saved.
- **A send is not lost or shown twice.** A retried request with the same
  idempotency key gets the first answer. Failure drills kill the worker in
  the middle of a send and cut the database for 30 seconds, and check that
  every device gets exactly one final attempt. Urgent sends have their own
  lane, so a large send never holds them up.
- **One program to run.** One Go program on Postgres, which holds both the
  data and the job queue. Everything stays on your own servers.
- **Every sender is a named service.** Each backend has its own keys, the
  topics it may send to, and its own limits per minute and per day.
- **Agents, with a lock on live.** AI agents use the hub through an MCP
  server with the same keys. Changes to live users stay off until a person
  turns them on at the server.

The behaviour is written as plain-English cases before the code, and each
case has its own test.

## Bellwire and Novu

[Novu](https://novu.co) is an open-source notification platform with many
channels, a workflow engine, an in-app inbox, a hosted cloud and a large list
of providers. It does much more than Bellwire, and it is the better choice
when you need those things.

| | Novu | Bellwire |
|---|---|---|
| Channels | In-app, email, SMS, push and chat | Push only |
| Providers | 22 email, 39 SMS, 19 chat and 8 push in its catalogue | Apple APNs and Google FCM |
| Workflows and timing | Workflows of steps across channels, with digest, delay and throttle | One push per send; scheduled, local-time and expiring sends |
| Wording and plurals | Liquid templates | ICU messages; six Arabic plural forms, checked on save |
| Translations | Translation keys per workflow and language, on Novu Cloud | Whole wording per language in each template; files for translators |
| In-app inbox | An embeddable `<Inbox />` component | None |
| Preferences | Per workflow, per subscriber and global, per channel, with a weekly schedule | A marketing opt-out only |
| Keys and permissions | A secret key per environment with full access | Named keys per service, seven scopes, test and live |
| Devices and tokens | A list of tokens per provider on each subscriber | One record per phone; dead tokens are retired |
| Where it runs | Novu Cloud, or self-hosted: API, worker, WebSocket and dashboard with MongoDB, Redis and S3 storage | Your own servers: one Go program and Postgres |
| Licence | MIT for most code; enterprise packages under a proprietary licence | No licence published yet; an open-source release is planned |
| Agents (MCP) | A hosted MCP server for Novu Cloud | An MCP server in the hub itself, with live writes off by default |
| Console | A web dashboard | Designed, not built yet |

**Where Novu is stronger**
- Many channels and providers, where Bellwire has push through Apple and Google only.
- Workflows with digest, delay and throttle steps.
- An in-app inbox and subscriber preferences.
- A hosted cloud, so there is nothing to run.
- A web dashboard today. Bellwire has an API, a command line and an MCP server, but no console yet.
- An open-source licence (MIT) for most of its code. Bellwire has not published a licence yet.

**Where Bellwire is stronger**
- Arabic wording: all six plural forms, checked when a template is saved.
- Less to run when you host it yourself: one program and Postgres.
- Keys scoped per backend service, with send rules and limits for each.
- One device record per phone, with its platform and Apple sandbox or production.
- An MCP server that runs on your own servers, with changes to live locked until a person unlocks them.

Pick Novu if you need more than push, an inbox, workflows or a hosted
service. Pick Bellwire if you need push only, on your own servers, with
Arabic wording and strict rules for each backend that sends.

Checked on 29 November 2026 against Novu's public documentation and repository. Both projects change; tell us if a line is out of date.

The code: [bellwire/bellwire](https://github.com/bellwire/bellwire)
