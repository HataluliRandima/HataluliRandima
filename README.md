<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Hataluli Randima: Software Engineer, Open Source Developer, Elixir and BEAM enthusiast">
</p>

<p align="center">
  <strong>Software Engineer · Open Source Developer · Elixir &amp; BEAM Enthusiast</strong><br>
  South Africa
</p>

I build Elixir libraries that make production systems easier to see into and harder to get wrong.
Most of my open-source work comes back to two questions: *what is this application actually doing?*
and *what must never leave it?*

## About

I work mainly with Elixir, Phoenix and OTP. I maintain four packages on Hex.pm, each written for a
problem that usually shows up only in production: a failed request that nobody can reconstruct,
a CSV export that drains the database connection pool, an audit log that quietly stores passwords.

I care most about the parts of a library that don't show in a demo. I want it to say what it cannot
see, to fail loudly rather than return partial results, to keep sensitive data out by default, and to
document its own limitations.

## Engineering interests

- **Observability on the BEAM**: telemetry, per-request diagnostics, query analysis
- **Application security**: redaction, safe defaults, keeping secrets out of logs and exports
- **Distributed systems**: OTP supervision, Presence and PubSub across clustered nodes
- **Database engineering**: PostgreSQL, Ecto, transactional guarantees, connection-pool behaviour
- **Developer productivity**: tools and CI checks that catch problems before they reach production

## Stack

- **Primary:** Elixir · Erlang/OTP · Phoenix · LiveView · Ecto · Oban
- **Data:** PostgreSQL
- **Infrastructure:** Docker · Linux · GitHub Actions
- **Also:** Python · JavaScript · Java · C#

## Open source

### Published on [Hex.pm](https://hex.pm/users/hatalulirandima)

**[TraceGuard](https://github.com/HataluliRandima/trace_guard)** &nbsp;
[![trace_guard on Hex.pm](https://img.shields.io/hexpm/v/trace_guard?style=flat-square&label=hex&color=10b981&labelColor=161b22)](https://hex.pm/packages/trace_guard)<br>
Redacted diagnostic reports for failed Phoenix requests. It ties Phoenix and Ecto telemetry to the
request that caused it (by process, never by timing), keeps only failures, and redacts sensitive keys
before the report leaves the request process. It runs as a library inside your app, with no agent and no external service.
[Docs](https://hexdocs.pm/trace_guard)

**[BeamExport](https://github.com/HataluliRandima/beam_export)** &nbsp;
[![beam_export on Hex.pm](https://img.shields.io/hexpm/v/beam_export?style=flat-square&label=hex&color=10b981&labelColor=161b22)](https://hex.pm/packages/beam_export)<br>
Memory-bounded CSV exports from Ecto queries or any enumerable, to files, iodata and Plug downloads.
HTTP downloads are staged on disk, so the database connection returns to the pool before a slow
client starts reading. File writes are atomic, and an export that doesn't finish returns an error
instead of a shorter file.
[Docs](https://hexdocs.pm/beam_export)

**[AuditTrailEx](https://github.com/HataluliRandima/audit)** &nbsp;
[![audit_trail_ex on Hex.pm](https://img.shields.io/hexpm/v/audit_trail_ex?style=flat-square&label=hex&color=10b981&labelColor=161b22)](https://hex.pm/packages/audit_trail_ex)<br>
Transaction-safe audit logging for Ecto. Audit events commit in the same transaction as the change,
updates store field-level diffs rather than full snapshots, and excluded or redacted fields never
reach the log. It integrates with `Ecto.Multi` and records actors such as users, API keys and
background workers.
[Docs](https://hexdocs.pm/audit_trail_ex)

**[TeleScope](https://github.com/HataluliRandima/tele_scope)** &nbsp;
[![tele_scope on Hex.pm](https://img.shields.io/hexpm/v/tele_scope?style=flat-square&label=hex&color=10b981&labelColor=161b22)](https://hex.pm/packages/tele_scope)<br>
Finds and checks the `:telemetry` events an Elixir or Erlang app and its dependencies can emit, using
static analysis of compiled `.beam` files and an opt-in runtime capture, and flags handlers and
metrics that reference events that don't exist.
[Docs](https://hexdocs.pm/tele_scope)

### In development

- **[LiveCollab](https://github.com/HataluliRandima/live_collab)**: multiplayer UI for Phoenix
  LiveView (presence, advisory field locks, live cursors, presenter scroll-following), built only on
  `Phoenix.Presence`, PubSub and LiveView hooks, with no Redis or external broker. *Pre-1.0.*
- **[Sightline](https://github.com/HataluliRandima/sightline)**: a dev-only Phoenix toolbar that
  shows the Ecto queries behind every LiveView event and points to the line causing an N+1, plus
  ExUnit assertions such as `refute_n_plus_one`. *Beta.*

## GitHub activity

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=HataluliRandima&show_icons=true&hide_border=true&hide_rank=true&hide=issues,contribs&bg_color=00000000&title_color=10b981&icon_color=10b981&text_color=8b949e" alt="GitHub statistics for HataluliRandima">
  <img height="150" src="https://streak-stats.demolab.com?user=HataluliRandima&hide_border=true&background=00000000&ring=10b981&fire=10b981&currStreakNum=10b981&currStreakLabel=10b981&sideNums=8b949e&sideLabels=8b949e&dates=6e7681&stroke=30363d" alt="GitHub contribution streak for HataluliRandima">
</p>

## Currently exploring

- Python for AI and machine-learning work alongside the BEAM
- Running clustered BEAM applications on Kubernetes
- Distributed consistency: what Presence and PubSub guarantee across nodes, and what they don't
- Secure-by-default library design and static analysis for Phoenix applications

## Elsewhere

[Website](https://hatalulirandima.co.za/) ·
[LinkedIn](https://www.linkedin.com/in/hataluli-randima-496824226) ·
[Hex.pm](https://hex.pm/users/hatalulirandima) ·
[Elixir Forum](https://elixirforum.com/u/HataluliRandima) ·
[Writing: Audit logging in Phoenix without leaking passwords](https://medium.com/@hataluli.randima/audit-logging-in-phoenix-without-leaking-passwords-c8d3876aca9a)
