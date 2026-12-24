---
title: "kernoid: One Sovereign Core for Email, Identity and Storage"
version: "v0.4 (draft)"
date: "December 2026"
status: Draft
---

> [!NOTE]
> v0.4 in review: brought up to kernoid 0.10 – building blocks for programs, spaces without a server, tasks, service
> accounts, digital credentials, the roadmap up to 0.10. v0.3 was kernoid 0.6 (2026-11-21). All chapters are drafted (2026-10-22); every chapter still has OPEN points
> – see the section "Open points" at the end. The v0.1 text is kept outside the repository (working folder `drafts/`).

# Executive Summary

**Email and identity are the core of every organisation's IT – and the core of its dependency.** Whoever runs an
organisation's mailboxes and its accounts also runs the logins to every other service, the calendars, the contacts
and, usually, the files. Many organisations have handed that core to Microsoft or Google – universities in the United
States, the United Kingdom and the Netherlands largely, those in Germany, France, Austria and Switzerland far
less[^heads-in-clouds]. Switching away is hard not
because good free software is missing, but because the free building blocks are separate systems: one for mail, one
for identity, one for files – each with its own users, its own administration and its own operations.

**The dependency has a price, and it showed again.** On 12 November 2026 Microsoft 365 failed worldwide – mail above
all, Teams and Copilot in parts – and almost a day later Microsoft was still restoring its services[^outage]. An
organisation that rents its core depends on one provider's operations, on its prices and on the law of the country
that provider is based in (see The Problem).

**kernoid is one system for that core.** kernoid is a self-hostable cloud application, written in Rust, that combines
an email and collaboration server with an identity provider and storage – as one program with one data model:

- **one identity** – an account is created once and can be at the same time the mailbox, the login for single
  sign-on and the owner of files; nothing has to be synchronised;
- **one administration** – users, groups, domains and policies are managed in one place;
- **one operation** – one application to deploy, update and monitor, built for containers and Kubernetes, with
  PostgreSQL for data, and S3-compatible object storage – or a folder on a single machine – for messages and files.

**Learned from proven free software, written as its own.** kernoid did not start from zero. It started from two
mature projects under the GNU AGPL-3.0: **Stalwart**, a mail and collaboration server written in Rust (SMTP, IMAP,
JMAP, CalDAV, CardDAV, WebDAV)[^stalwart], and **Zitadel**, an identity provider with OpenID Connect, SAML 2.0,
SCIM 2.0 and passkeys[^zitadel]. Its first releases took over parts of Stalwart's code; since version 0.6 (November
2026) every line of kernoid is its own, written from the RFCs and specifications. What it owes both projects – their
concepts, and Zitadel's model of identity above all – it says by name.

**Everything included, for everyone.** kernoid is free software under the GNU AGPL-3.0, and the free
release is the full product: single sign-on, provisioning, multi-tenancy and clustering are part of it – the very
features that other projects reserve for a paid edition; Stalwart, for example, lists SCIM provisioning and
multi-tenancy with per-tenant identity backends as enterprise features[^stalwart-ee]. kernoid collects no telemetry.

**A falkOSS project.** kernoid is published by falkOSS, a non-profit company for free software in formation in
Falkensee near Berlin **[OPEN: status of the incorporation and of the non-profit recognition at publication]**.
falkOSS holds the name and funds the development; the technical direction lies with the project. As soon as kernoid
is stable, falkOSS will run its own email on it.

# The Problem

> [!NOTE]
> Merges v0.1 "The Problem" and "Why Existing Solutions Fail". Dropped from v0.1: all unsourced statistics (95 %,
> 68 %, 67 %, 23 %, 34 %, 1.2 FTE, 47 SaaS), the example of a public-sector suite, "The Window Is Closing", the claims about
> Nextcloud and Keycloak (SAML and SSO are free in both).
> Added 2026-11-13: the outage of 12 November 2026, the hearing in the French Senate, the rulings on data
> protection, the figures on dependency, AI assistants, Schleswig-Holstein and the Commission's proposal – every
> statement with a source checked that day. Recheck the outage once Microsoft's report is published.

## Whoever runs the core holds the keys

Every other service of an organisation hangs on two things: the **login**, which single sign-on hands out for all
applications, and the **email address**, to which every account outside single sign-on sends its password resets.
Whoever operates mail and identity can let people in and lock them out – everywhere at once.

That is not a theoretical risk. Providers based in the United States must hand over data on request "regardless of
whether such communication, record, or other information is located within or outside of the United States"[^cloud-act]
– a European data centre does not change that. Microsoft says so itself: asked under oath in the French Senate in
June 2025 whether he could guarantee that data of French citizens would never be handed over on an order of the US
government without the explicit agreement of the French authorities, the company's director of public and legal
affairs in France answered: "No, I cannot guarantee it, but, once again, it has never happened so far."[^senat]

And in May 2025 the chief prosecutor of the International Criminal Court lost access to his Microsoft email after the
US sanctioned the court; Microsoft states that it never stopped its services to the court itself[^icc]. Whatever
happened in detail: an organisation that does not run its core itself does not decide alone who keeps access to it.

Whether such services can be used lawfully at all has kept courts and regulators busy for a decade. The Court of
Justice of the European Union declared the first two frameworks for transferring personal data to the United States
invalid, in 2015 and in 2020; the third was upheld at first instance in September 2025, and an appeal was
lodged[^dpf] **[OPEN: state of the appeal at publication]**. In March 2024 the European Data Protection Supervisor
found that the European Commission itself had infringed data protection law in using Microsoft 365, and ordered it to
suspend the data flows to countries outside the EU and the EEA without an adequacy decision; it took a formal
decision, changed contracts and sixteen months until the supervisor found the infringements remedied[^edps].

## When one provider stops, everyone stops

On Thursday, 12 November 2026, Microsoft 365 failed worldwide. Microsoft's advisory named Exchange Online, Teams,
SharePoint Online, Copilot and Defender; within about an hour, reports had come in from 74 countries and territories.
More than twelve hours later Microsoft spoke of only "marginal success" in restoring its services; almost a day after
the start it was still at work and had extended to 48 hours the time for which delayed mail is kept and tried again.
Among those reported as hit were government systems in Singapore and Japan, the Supreme Court of the Philippines,
Australia's federal police and parts of Britain's National Health Service. Microsoft says it has found no malicious
activity behind the failure, apologised and announced a report **[OPEN: cause and total duration, once Microsoft's
report is published]**. It was not the first failure of the year: in January Microsoft 365 was down across North
America for almost ten hours, and in late August thousands of Outlook users worldwide were locked out of their
mailboxes[^outage].

Running the core oneself does not prevent failures – servers fail everywhere. It changes what a failure is. When one
worldwide service stops, organisations in dozens of countries stop in the same hour, and their administrators can do
little more than wait for the provider. When an organisation's own installation stops, it stops alone – and the
organisation, or the operator it has chosen, decides beforehand what to spend on preventing that, and afterwards how
to recover: from its backup, on other machines, with another provider.

## The dependency grows

Left alone, the dependency does not shrink:

- **In money.** The German federal administration and the bodies it funds obtained Microsoft licences worth 481.4
  million euros in 2025 – after 347.7 million in 2024 and 274.1 million in 2023. For the federal states and the
  municipalities the government has no reliable figures[^bund-licences].
- **In the market.** European providers hold about 15 % of Europe's cloud market, down from 29 % in 2017; Amazon,
  Microsoft and Google together hold 70 %[^synergy].
- **In layers.** Office software now brings its AI assistant along: Microsoft 365 Copilot was among the services that
  failed on 12 November. Two days earlier the US company Anthropic had added spreadsheets and whiteboards to its
  assistant Claude – "a step closer to being a complete office suite", as one trade publication put
  it[^claude-office]. A new supplier is not a new jurisdiction: for its business products Anthropic states that "data
  is stored in the US"[^anthropic-data]. And the layers hang on each other – the failure of 12 November also hit
  integrations that OpenAI and Anthropic rely on[^outage].

An assistant is only as useful as the mail, the calendars and the files it may read. So the core becomes more
valuable with every layer built on it – and the question of who runs it more important.

## Leaving is possible – and it is work

Organisations draw their conclusions. The German state of Schleswig-Holstein moved the mail of its administration
from Microsoft Exchange and Outlook to Open-Xchange and Thunderbird: more than 40,000 mailboxes with well over 100
million mails and calendar entries, in six months, completed at the beginning of October 2025. "We want to become
independent of large tech companies," said the minister responsible – who had also admitted errors during the move in
a letter to all employees; they had complained about downtime and delayed mail. SharePoint is being replaced
separately, by Nextcloud[^sh].

Lawmakers follow. In June 2026 the European Commission proposed a Cloud and AI Development Act: public bodies would
choose cloud services by four levels of assurance – from the second level on with demonstrated independence from
third countries – and encourage the use of open-source components. The proposal is now with the European Parliament
and the Council[^cada].

The debate is loudest in Europe, but the problem is not a European one: it is the same for every organisation whose
core runs under another country's law and on another company's machines. The way out is the same everywhere, too – it
leads through free software, and it is work, because of what that free software is made of.

## Free building blocks, separate systems

There is good free software for every part of the core – mail servers, identity providers, file services. But each is
its own system with its own accounts. A self-hosted setup typically connects them: the mail server reads its users
from a directory over LDAP, accepts logins from an identity provider over OpenID Connect, or has its accounts created
and removed by that identity provider over SCIM. Stalwart, for example, offers all three ways next to its internal
directory[^stalwart-directory].

Connected systems are not one system:

- **An account exists several times** – in the identity provider, in the mail server, in the file service – and
  every copy has to be created, changed and removed. If one connection fails, a person who left keeps a working
  mailbox, or a new colleague has none.
- **Rights live in several places.** Who may read a shared mailbox, who may open a folder, who is administrator:
  each system answers that itself.
- **Operation multiplies:** several administration interfaces, several update cycles, several backups, several
  sets of logs to look at when something goes wrong.

That is not a weakness of the individual projects. It follows from building the core out of separate systems.

## The connecting parts cost extra

Many free projects finance themselves through a paid edition – a legitimate model. But what moves into the paid
edition is often exactly what connects systems or serves many organisations at once:

- Stalwart lists SCIM provisioning and multi-tenancy with per-tenant identity backends as enterprise
  features[^stalwart-ee].
- authentik reserves provisioning to Google Workspace and Microsoft Entra ID, among others, for its enterprise
  edition[^authentik-ee].

An organisation that wants to run its core seriously ends up paying in several places – or living without these
features.

## Mail has to arrive

A mail server can be configured perfectly and its messages still land in the spam folder. The large mailbox
providers set the rules: since February 2024 Google requires SPF or DKIM, valid reverse DNS and TLS from every
sender, and from bulk senders also DMARC and one-click unsubscribe[^google-senders]; Microsoft applies similar
rules to domains that send 5,000 or more messages to Outlook.com[^microsoft-senders]. Beyond those rules, a new server's address
has no sending history – and reputation cannot be configured.

kernoid makes the configurable part the default and checks it: it shows when SPF, DKIM, DMARC, reverse DNS or
MTA-STS are missing or wrong. Reputation it cannot create – but a new installation can send through a relay of the
operator's choice until its own address has built a history.

# Positioning

> [!NOTE]
> Took up v0.1 "The Vision" (build vs. integrate, open standards); the chapter is dropped.

## What kernoid is

kernoid is **one application** for an organisation's core services:

| Area | Scope |
|---|---|
| Email | SMTP (in and out), IMAP, JMAP; spam and phishing filtering; SPF, DKIM, DMARC, MTA-STS, DANE |
| Collaboration | calendars and contacts (CalDAV, CardDAV, JMAP), sharing |
| Storage | files with sync, sharing and versions – kernoid's own storage, with first-party apps (see below) |
| Identity | accounts, groups, roles; OpenID Connect, OAuth 2.0, SAML 2.0, SCIM 2.0, LDAP; MFA and passkeys |
| Administration | one interface and one API for all of the above, multi-tenancy |
| Operation | self-hosted on Docker or Kubernetes; needs only PostgreSQL, and S3-compatible object storage or a folder |

Mailbox, login and file owner are **one object** – an account that is whichever of them it needs to be. That is the
difference to running a mail server and an identity provider side by side and connecting them.

## Everything included

**The free release is the full product.** Single sign-on, provisioning, multi-tenancy, clustering, audit logs –
everything an organisation needs to run its core seriously – is part of every kernoid release, for everyone. There is
one edition, and it is free.

kernoid is funded through falkOSS – by donations, grants and the service providers who build on it – not by holding
features back (see Governance and Funding).

## Apps and protocol

kernoid comes with **first-party apps**: the web app and the terminal app, and one app for desktop and mobile, built
with Flutter for macOS, iOS, Linux, Android and Windows – published as an unsigned preview with each pre-release, in
the app stores with the first stable release. The web app is a
progressive web app written in TypeScript; with it comes a **TypeScript SDK**, so that anyone can build kernoid's
login, or more, into their own web application. The terminal app and the desktop and mobile app build on a **Rust
SDK**: the protocol, file sync and end-to-end encryption, published as libraries anyone can use. End-to-end
encryption is a focus of the apps: what one sets up by hand in other mail programs, they do by themselves.

The apps speak an **open, documented protocol**; anyone can write their own apps and clients against it, and existing
clients keep working through the standard protocols (IMAP, JMAP, CalDAV, CardDAV, WebDAV).

For file sync, kernoid adopts an existing open protocol: **JMAP for files** (`FileNode`, an IETF
draft[^filenode]), so that one protocol family serves mail, calendars, contacts and files; WebDAV serves the programs
that speak it.

The licences are split on purpose:

| Part | Licence | Why |
|---|---|---|
| Server (kernoid) | GNU AGPL-3.0-or-later | whoever offers kernoid as a service must share their changes |
| Web app and terminal app | GNU AGPL-3.0-or-later | they live with the server – the web app is served by it – and use only the protocol and the MIT libraries |
| App for desktop and mobile, the app kit and the client libraries (SDKs) | MIT | the app can be distributed through app stores; anyone can build on them |
| Protocol specification | CC BY 4.0, freely implementable | no client depends on kernoid's own apps |

The apps are decoupled from the server: they share no code with it, only the protocol. The web app and the terminal
app are under the server's licence, but they too use only the protocol and the MIT libraries, not the server's code.

## No lock-in, not even to kernoid

kernoid speaks the open standards in both directions: mail over IMAP and JMAP, calendars and contacts over CalDAV
and CardDAV, files over WebDAV, accounts over SCIM and LDAP. The same protocols that bring an organisation's data
into kernoid take it out again. An organisation that leaves kernoid takes its data with it, in standard formats.

## Where it comes from

kernoid stands on the work of others and says so: it began with **Stalwart**'s code for mail and collaboration and
carries **Zitadel**'s concepts for identity over to Rust; since 0.6 its code is its own – see Learning from Stalwart
and Zitadel.

## The name

```
Kern    German      → core
kerno   Esperanto   → core
kerno + id          → kernoid
kern0id, 0 as o     → kerno.id
kern0id, without 0  → kern.id
kernoid, OIDC       → OpenID Connect
```

*Kern* is German for core, and *kerno* is Esperanto for core. Both are in the wordmark `kern0id`: read the 0 as
an o and it says **kerno.id**, leave it out and it says **kern.id** – the core, with identity; the dot in the 0 is
the dot of the domain. kernoid joins the two: *kerno* and *id*. The *oid* also winks at OpenID Connect (OIDC), the
protocol kernoid logs people in with, and, as an aside, at mathematics: the kernel of a map, and *-oid* as in monoid –
kernel and monoid make kernoid.

## What kernoid is not

- **Not an integration layer** on top of separate servers – it is one system.
- **Not an office suite.** kernoid builds where integration is the problem – the core – and connects where
  integration already works: documents, video and chat come from proven free software that logs in through kernoid
  (see Integrations).
- **Not a hosting company.** kernoid is software that anyone can run. Managed hosting is offered by others: by
  providers of the operator's choice, and planned by a separate company **[OPEN: name, timing]**. falkOSS itself
  hosts kernoid only for non-profit purposes.

## Why Rust

kernoid handles the most sensitive data an organisation has: its mail and its accounts. Rust removes whole classes
of memory-safety bugs – the kind of mistake, with pointers in C and C++, behind around 70 % of the high-severity
security bugs in the Chromium browser[^memory-safety]. It delivers the performance needed to serve many tenants from
few machines, and one language runs from the server to the core the apps share.

# Architecture

> [!NOTE]
> Rewritten from scratch. Decided 2026-10-22: one image with roles; identity and administration event-sourced like
> Zitadel; no dependencies beyond PostgreSQL and S3; end-to-end encryption for files as a later goal, not in 1.0.
> Changed 2026-10-30: end-to-end encryption (KPR 0006) comes in 0.2 – in the web app and the terminal app, and in
> the app for desktop and mobile from its first version.
> Dropped from v0.1: SQLite and single-binary deployment, Maildir, the fixed choice of Dioxus, "proprietary sync",
> managed hosting run by a foundation.

## One data model

kernoid is built around a few objects that every part of the system shares:

- An **instance** is one identity provider with its own domains and its own administrators; it holds tenants. An
  installation usually runs one instance – several serve a managed service or an umbrella organisation without
  separate deployments.
- A **tenant** is an organisation: its domains, its policies, its administrators. An account's address names its
  tenant: `alice@example.org` belongs to the tenant that owns `example.org`.
- An **account** belongs to a tenant and can be at the same time a login, a mailbox, the owner of calendars and
  contacts and the owner of files – whichever it needs; the tenant decides who gets which.
- A **group** collects accounts and is at the same time a mailing list and the one to give rights to on mailboxes,
  calendars and folders – one object instead of three.
- A **shared mailbox** has an address but no person behind it (info@, support@); rights decide who works with it.
- A **drive** holds folders that belong to the tenant, not to a person; accounts and groups get rights to them.
- A **resource** – a room, a device – has an address and a calendar and can be booked **[OPEN: not built yet]**.
- A **service account** belongs to a machine or an application and logs in with a secret of its own instead of a
  person's password; a role says what it may administer.
- **Roles** say what an account or a group may do – one rights model for mailboxes, calendars, folders and
  administration.
- **Applications** are the other services of a tenant that log in through kernoid over OpenID Connect or SAML.

Because these objects exist once, there is nothing to synchronise inside kernoid: an account that is disabled can no
longer log in, receive mail or open files – in one step.

## Components

| Component | Does | Protocols |
|---|---|---|
| Identity and auth | accounts, groups, roles, login, MFA and passkeys, single sign-on for other applications | OpenID Connect, OAuth 2.0, SAML 2.0, SCIM 2.0, LDAP |
| Mail | receiving, filtering, storing and sending mail | SMTP, IMAP, JMAP |
| Collaboration | calendars, tasks, contacts, sharing | CalDAV, CardDAV, JMAP |
| Storage and sync | files, folders, versions, sharing, sync with the apps | JMAP for files, WebDAV |
| Administration | one interface and one API for all of the above | REST (described with OpenAPI) and GraphQL, over HTTPS with JSON |

All components are parts of one program, not separate services: they use the same objects and the same rights
model directly.

## Modules

> [!NOTE]
> Decided 2026-10-23: modules maintained by the kernoid project are compiled in; services of others connect from
> outside through actions and hooks (see Integrations), before 1.0; no foreign code in kernoid's process.

The core – identity, mail, collaboration, storage – is always there. Everything that connects kernoid to a particular
outside service is a **module**: video meetings with Jitsi, editing documents with office software over WOPI, virus
scanning, external key management, DNS automation, moving over from other services, SCIM connections to specific
services – and further modules as integrations are added (see Integrations; for the order, see Roadmap).

- Modules are maintained by the kernoid project in its own repository and **compiled into the one image**: they are
  tested and released together with the core, and no code is loaded at run time.
- Modules are **off by default** and are switched on where they are needed – per installation, and per tenant.
- A module that is off does nothing: it opens no ports and runs no background jobs.
- Modules are part of the same free release. They are not add-ons that cost extra – *everything included* applies to
  them as well.

A service that speaks an open standard needs no module: whatever logs in over OpenID Connect or takes accounts over
SCIM works with kernoid as it is. Everyone else extends kernoid from outside, with actions and hooks (see
Integrations).

## Data

kernoid needs **PostgreSQL**, and **S3-compatible object storage** – or, on a single machine, a folder – for the content
of mail and files; nothing else:

- **Identity and administration** are stored as events, following Zitadel, which is built on the event-sourcing
  pattern and gets its audit trail from it[^zitadel-events]. Every change to an account, a role or a policy is an
  event; the current state is derived from them. The audit log is not an extra feature, it is the data.
- **Mail, calendars, tasks and contacts:** structure and metadata in PostgreSQL, message bodies and attachments in object
  storage.
- **Files:** folders, versions and rights in PostgreSQL, content in object storage.
- **Search and coordination** between instances run on PostgreSQL as well; an external search index can be added
  later as an option for large installations, but is never required.

## Operation

kernoid ships as **one container image**. Configuration decides which roles a process takes on: in a small
installation one process does everything; in a large one, receiving mail, IMAP and JMAP, the web interface and API,
and background jobs run as separate, independently scaled groups of processes. The processes keep no state of their
own – everything lives in PostgreSQL and object storage – so they can be added, removed and updated one after
another.

kernoid comes with **Docker Compose** files for small installations and a **Kubernetes operator** with a Helm chart
for large ones, which also runs the database migrations on upgrades **[OPEN: backups through the operator; upgrade
policy and supported versions]**.

## Security

- **Memory safety:** written in Rust, see Why Rust.
- **In transit:** TLS for every protocol, MTA-STS and DANE for mail between servers. Every TLS connection prefers a
  key exchange that quantum computers cannot break later (ML-KEM[^ml-kem] together with X25519), and falls back to
  X25519 for the other side's sake. kernoid terminates TLS itself
  or runs behind a reverse proxy such as Caddy, nginx or Traefik; it believes forwarded headers only from proxies
  it is configured to trust.
- **At rest:** kernoid encrypts message and file content itself, with a key per tenant, before it goes to object
  storage – the storage provider only ever sees ciphertext. PostgreSQL is encrypted by the storage layer below it.
  The tenant keys are protected by a main key from the configuration, or held in an external key store through a
  module (see Modules). Both kinds of keys can be rotated: new content uses the new tenant key while older content
  stays readable, and a new main key wraps all tenant keys again.
- **Login:** MFA and passkeys for every account; policies per tenant.
- **Traceability:** every change to identity and administration is an event (see Data).
- **End-to-end encryption:** mail, folders, calendars and contacts that only their owners can read – not the
  operator, not kernoid – with OpenPGP. It is a setting, because other software cannot read what is encrypted; in
  kernoid's own apps it simply works – in the web app and the terminal app since 0.2, in the app for desktop and
  mobile from its first version. Only code the user does not load from the server protects against the operator, so
  the native apps matter for it.
- **Review:** an external security audit takes place before 1.0, and its results are published **[OPEN: funding of
  the audit]**.

# Learning from Stalwart and Zitadel

> [!NOTE]
> Decided 2026-10-22: kernoid's own files AGPL-3.0-or-later, taken-over files keep AGPL-3.0-only; code ported from
> Zitadel's source counts as a derivative work. Rewritten 2026-11-21 for kernoid 0.6: everything taken over is
> replaced by kernoid's own code. Stalwart figures come from counting the SPDX headers of the `.rs` files on `main`
> at commit `aa47d8e` (2026-10-22).

kernoid did not start from zero. Two mature free projects had solved large parts of what it needs: Stalwart for mail
and collaboration, Zitadel for identity. This chapter says what kernoid learned and took from them, how that changed,
and how it deals with both projects.

## Stalwart: from taken-over code to kernoid's own

Stalwart is a mail and collaboration server written in Rust[^stalwart]. To get going, kernoid's first releases took
over Stalwart code where it fitted – copied **once**, without anything under the enterprise licence, and adapted to
kernoid's own data model: the protocol parsers for IMAP and for WebDAV, CalDAV and CardDAV, the SMTP session and
client, DANE and MTA-STS, threading, scheduling, the calendar logic and Stalwart's libraries for calendars, contacts
and Sieve; its libraries for parsing, authenticating, building and sending mail were dependencies.

With version 0.6 (November 2026) kernoid replaced all of it with its own code, written from the RFCs and
specifications without reading the code it replaced: the protocols, mail authentication (SPF, DKIM, DMARC, ARC), the
reading and writing of messages, Sieve, calendars and contacts (`kernoid-pim`) – and beyond Stalwart, passkeys,
XML signatures for SAML, LDAP, ACME and the client for object storage. Since then kernoid contains no code of
Stalwart's and depends on none of its libraries.

Stalwart is published under two licences, and every source file says which applies[^stalwart-spdx]:

| Files (Rust, `main`, 2026-10-22) | Licence | kernoid, while it took code over |
|---|---|---|
| 907 | `AGPL-3.0-only OR LicenseRef-SEL` – free choice | took them under the AGPL-3.0 |
| 102 | `LicenseRef-SEL` only (Stalwart Enterprise License) | took nothing – among them all of SCIM |
| 52 of the 907 | contain sections marked `SPDX-SnippetBegin` … `SPDX-SnippetEnd` under `LicenseRef-SEL` | removed these sections |

What Stalwart reserves for its enterprise edition – SCIM provisioning, parts of multi-tenancy – kernoid wrote itself
from the start. An automated check still keeps the rule: no file and no section under `LicenseRef-SEL` ever enters
kernoid's repository.

## Zitadel: concepts

Zitadel is an identity provider written in Go, under AGPL-3.0-only; some parts are under Apache-2.0 (API definitions,
documentation) or MIT (the login application, client packages)[^zitadel-licensing]. kernoid carries over Zitadel's
event model, its multi-tenancy, its projects and project grants, its login names and the linking of external logins,
and the shape of its protocols – OpenID Connect, OAuth 2.0, SAML 2.0, SCIM 2.0 – and implements them in Rust from the
specifications and Zitadel's documentation. No code has been ported from Zitadel's source.

A translation from Go to Rust would still be a derivative work. kernoid therefore keeps a clear line: **code written
while reading Zitadel's source would be marked as derived from Zitadel** and keep its licence and copyright notice.
kernoid's login page is its own, written for kernoid; it takes nothing from Zitadel's login application.

## Licences in one repository

- **kernoid's own code** is under the AGPL-3.0-or-later – since 0.6 that is all of the server, the web app and the
  terminal app; the app kit and the app for desktop and mobile are under MIT.
- **Code taken over** in the future – from Stalwart or derived from Zitadel – would keep the AGPL-3.0-only, its
  copyright notice and a note of its origin.
- **The apps are not affected:** they share no code with the server (see Apps and protocol).

Every file names its licence and its authors in SPDX headers; a credits file
([CREDITS.md](https://github.com/kernoid/kernoid/blob/main/CREDITS.md)) tells what kernoid took from whom, and when it
was replaced. kernoid follows the REUSE specification, so every file's licence and copyright can be checked by
machine[^reuse].

## Working with the upstreams

kernoid is not a fork that follows Stalwart or Zitadel release by release. What it learns along the way goes back
where the projects accept it:

- **Zitadel** accepts contributions under Apache-2.0[^zitadel-licensing].
- **Stalwart** currently accepts only bug fixes and translations, only from contributors it has vouched for, only
  under its Fiduciary Contributor License Agreement, and no AI-generated code[^stalwart-contributing]. kernoid
  reports what it finds within these rules.

**[OPEN: contact with both projects before publication]**

# Integrations

> [!NOTE]
> From v0.1 "What We Build vs. What We Integrate". Dropped: "certified integrations", CryptPad, the fixed
> milestones per integration.

kernoid builds the core and leaves the rest to free software that already works: documents, video and chat. These
services do not become part of kernoid; the operator runs them next to it, and they connect to kernoid through open
standards. Where a service needs more than a standard, kernoid has an optional module for it (see Modules) – an
organisation that uses no video conferencing never has to think about Jitsi.

## How services connect

| Need | Standard | kernoid's part |
|---|---|---|
| Login | OpenID Connect, SAML 2.0 | identity provider: one login for every connected service |
| Accounts in other services | SCIM 2.0 | accepts accounts from outside, and creates and removes accounts in connected services – leaving the organisation ends access everywhere in one step |
| Directory for older software | LDAP | directory that such software can read |
| Editing files in place | WOPI | file host that office software opens and saves files on |

Any service that supports one of these standards can use kernoid without changes to either side.

## Planned integrations

- **Documents:** Collabora Online and ONLYOFFICE Docs open and save files on a file host over
  WOPI[^office-wopi]. kernoid's storage acts as that host, so documents are edited where they are stored, with
  kernoid's rights. The WOPI module comes before 1.0 (see Roadmap).
- **Video:** Jitsi Meet authenticates users internally, over LDAP or with signed tokens (JWT); its documentation
  names no OpenID Connect[^jitsi-auth]. kernoid's Jitsi module issues these tokens for logged-in
  accounts – no extra service is needed – and adds a meeting to an event with one click.
- **Chat:** for Matrix, the Matrix Authentication Service accepts an upstream OpenID Connect provider, but no
  SAML[^mas-oidc]. kernoid is that provider.

Further integrations follow when someone needs them and tests them.

## Actions and hooks

Services that kernoid has no module for still take part in what happens in it – as separate services that talk to
kernoid over the network, written in any language, maintained by anyone:

- **Actions** tell a service what happened – an account was created, a member left a group – signed, in order, and
  retried until delivered.
- **Hooks** let a service take part in a decision while it is made: whether a login may go ahead, whether a message
  is accepted, what an account receives in another system. kernoid waits for the answer only as long as configured
  and then follows the policy set for that hook: allow or deny.
- An integration describes itself in a **manifest**: the events it receives, the hooks it answers, the rights it needs.
  A tenant's administrator installs it and sees what it may do; it works with a service account limited to exactly
  that.
- What integrations see is a **public, versioned set of events**, separate from kernoid's internal events – kernoid
  can change its data model without breaking them.

An integration shares no code with kernoid, only the network interface **[OPEN: confirm what this means for the
licences of integrations before publication]**. Actions exist since 0.10, as webhooks; hooks and manifests follow before 1.0 (see Roadmap).

## What an integration means

An integration is listed when it has been tested against a released version of kernoid and its setup is documented.
There is no certification and no partner programme behind it; the setup guides are part of kernoid's
documentation.

# Governance and Funding

> [!NOTE]
> Rewritten from v0.1 "Governance & Sustainability". Dropped: the "kernoid Foundation" gGmbH, sponsor tiers with a
> board seat, Apache-2.0/MIT for the server. Before publication: resolution of the falkOSS shareholders on kernoid
> (§ 7 (3) no. 4 of the articles); check the state of incorporation and of the articles. No personal data here.

## A falkOSS project

kernoid is published by **falkOSS – Falcon Lake Open Source Software gUG (haftungsbeschränkt) i. G.**, a non-profit
company for free software in Falkensee near Berlin, currently in formation **[OPEN: state of incorporation and of
the non-profit recognition at publication]**. falkOSS holds kernoid's name, logo, domains and GitHub organisation
and funds its development. kernoid keeps its own identity; falkOSS appears as its publisher.

The technical direction lies with the project. A small group of maintainers decides; larger changes – to the
protocol, the data model or the licences – are first published as a proposal and discussed in the open: a KPR,
*Kerna Protokola Regularo* (Esperanto for "the core's set of protocol rules"), numbered like KPR 0012, so that it is
never mistaken for an IETF RFC.
Whoever contributes well over time can become a maintainer.

## Principles

Two principles of falkOSS apply to every falkOSS project and are part of its articles of association **[OPEN: until
notarisation, a draft]**:

- **Everything included.** The free release is the whole product: one edition, no enterprise or pro edition, no
  licence keys, no subscriptions, no features released later for paying customers. Money is earned for work –
  operation, support, development – never for unlocking.
- **No telemetry.** kernoid sends no usage data anywhere. Exceptions are only what is technically necessary, what
  the user starts themselves, and what an operator explicitly opts into.

## Licences

| Part | Licence |
|---|---|
| Server | GNU AGPL-3.0-or-later (see Learning from Stalwart and Zitadel) |
| Web app and terminal app | GNU AGPL-3.0-or-later |
| App for desktop and mobile, app kit, client libraries | MIT |
| Protocol specification | CC BY 4.0 |
| Documentation and this whitepaper | CC BY 4.0 – like the specification, so that text moves freely between them |
| Logo and icons (the artwork) | CC BY-ND 4.0 – to be passed on unchanged |
| Name and brand | not covered by the licences; held by falkOSS, which registers "kernoid" as a word mark once it is incorporated |

Contributions are accepted under the Developer Certificate of Origin (`git commit -s`) – there is no contributor
licence agreement, and nobody gets rights to the code that others do not have.

## Funding

kernoid is funded through falkOSS, by:

- **donations** – tax-deductible once falkOSS is recognised as non-profit;
- **grants** for open digital infrastructure, such as those of the Sovereign Tech Agency[^sta] or NLnet's NGI Zero
  funds[^nlnet] **[OPEN: which programmes fit and accept a project at kernoid's stage]**;
- **work** for organisations that build on kernoid: support, development of features they need – which then go into
  the one free release.

The roadmap (see Roadmap) is planned with two to three full-time developers; budgets are part of the individual
grant applications.

## Managed service

falkOSS does not sell kernoid as a service. A **separate company** is planned to offer managed hosting
**[OPEN: name, timing]**; any other provider can do the same. That company runs the same software under the same
licence and has no rights that other providers lack.

falkOSS itself hosts kernoid only for non-profit purposes – and runs its own email on kernoid as soon as it is
stable.

# Roadmap

> [!NOTE]
> Decided 2026-10-29, replacing the alpha and beta and the windows counted from the start of funded development: two
> phases, **pre-release (0.x)** and **stable (1.0)**; the first stable release ready for production and used by
> falkOSS itself. Files, calendars and contacts came forward into 0.1; virus scanning and Jitsi come with
> 0.2. Earlier: decided 2026-10-23, the modules come in the order below. Changed 2026-10-30: the app for desktop and
> mobile is built now and comes with 1.0; 1.0 comes once falkOSS is incorporated and holds the app stores' developer
> accounts – no longer "summer 2027". Updated 2026-12-24: 0.7 to 0.10
> released.

The order is fixed; the timing is an aim, not a promise – with fewer people or less money, it moves.

| Phase | Version | Content |
|---|---|---|
| Pre-release | 0.1 (released 2026-10-28) | identity and single sign-on, mail, calendars and contacts, files, the web app and a terminal app |
| | 0.2 (released 2026-10-30) | the core completed: public links, resumable uploads, LDAP, the Kubernetes operator; end-to-end encryption; virus scanning and Jitsi as the first modules |
| | 0.3 (released 2026-11-04) | files in the system: folders of a computer kept in step, the stores in the system's file managers |
| | 0.5 (released 2026-11-20) | a suite of building blocks: an installation runs only the services it wants; other programs log in with kernoid or build its identity in; end-to-end encrypted vaults on spaces with a relay |
| | 0.6 (released 2026-11-21) | kernoid's own code throughout, written from the RFCs; the server's building blocks on crates.io |
| | 0.7 (released 2026-11-26) | encrypted streams hardened after a review; programs embed the app kit; a server as a node of a space |
| | 0.8 (released 2026-12-16) | spaces work offline and are founded without a relay; signed events and checkpoints; Nix and NixOS |
| | 0.9 (released 2026-12-20) | building blocks for programs: evidence, access, search, jobs, notifications, privacy; service accounts; digital credentials |
| | 0.10 (released 2026-12-24) | tasks over JMAP; SDKs for TypeScript and Flutter; webhooks; a complete administration API; folders kept in step without any server |
| | further 0.x | WOPI, external key management, DNS automation, moving over; hooks for other systems; a provider for OpenTofu; the app for desktop and mobile; external security audit |
| Stable | 1.0, once falkOSS is incorporated and holds the app stores' developer accounts | ready for production, with the app for desktop and mobile; falkOSS runs its own email, logins and files on it |

Throughout the pre-release phase, kernoid's own apps are the **web app** and the **terminal app**; they are made as
good as the core. The **app for desktop and mobile** is built alongside and comes as an unsigned preview with each
pre-release; in the app stores it comes with 1.0 – publishing it there needs falkOSS as a legal entity with developer
accounts. Everything else connects over the open
protocols.

## 0.1 – the first pre-release

- tenants, accounts, groups, roles, projects – as events, with the audit trail as data
- login with MFA and passkeys; OpenID Connect and OAuth 2.0 for other applications; SAML 2.0 and OpenID Connect
  federation; SCIM 2.0
- mail: SMTP in and out, IMAP, JMAP, spam filtering, SPF, DKIM and DMARC
- calendars and contacts (CalDAV, CardDAV, JMAP); files with versions, sharing, team folders and WebDAV
- the web app with administration, the terminal app; one container image with Docker Compose, PostgreSQL and object
  storage

Pre-releases are for testing, not for production data.

## 0.2 – the core completed, the first modules

- public links to files, uploads that resume after a broken connection
- LDAP for programs that need it; the open points of mail (SRS, sending as a group, OAUTHBEARER, IMAP `SORT` and
  `THREAD`)
- running in separate roles across several instances, with the Kubernetes operator
- **end-to-end encryption** with OpenPGP – mail, vaults (encrypted folders), calendars and address books – in the
  web app and the terminal app (KPR 0006)
- **virus scanning** of incoming mail and uploaded files, and **Jitsi** – video meetings with kernoid's login – as the
  first modules
- what testing 0.1 turns up

Push notifications without any provider's account – Web Push for the web app, UnifiedPush for Android – follow in 0.x
(KPR 0019).

## 0.3 to 0.10

- **0.3** – files in the system: folders of a computer kept in step with kernoid, the stores in Android's Files app
  and in Windows Explorer; in Finder and the iPhone's Files app once the app is signed
- **0.5** – a suite of building blocks (KPR 0008): each installation runs only the services it wants, down to
  identity alone or a relay alone; other programs log in with kernoid or build its identity into their own server
  (KPR 0008); the foundation of end-to-end encrypted spaces and a relay (KPR 0012), with vaults on spaces in the
  web app, the terminal app and the app; the parts apps use as one kit under MIT (KPR 0008)
- **0.6** – kernoid's own code throughout: everything taken over from Stalwart, and the libraries for calendars and
  contacts, mail, Sieve, passkeys, SAML signatures, LDAP, ACME and object storage, replaced by code written from the
  RFCs and specifications – no OpenSSL any more; the server's crates on crates.io
- **0.7** – the encrypted streams of spaces (KPR 0012) hardened after an internal review – not the external audit,
  which is still to come –; kernoid's app kit inside other programs; a server as one more node of a space
- **0.8** – spaces work offline: written locally, sent once the relay is reached; signed events, checkpoints and heads
  (KPR 0013); a trash for drives; Web Push; packages for Nix and a NixOS module
- **0.9** – building blocks any program can take (KPR 0008): evidence and time stamps, access by relationships, search on
  the device, jobs and runners, notifications, privacy and retention; service accounts; digital credentials for
  identity wallets (KPR 0022)
- **0.10** – for the first who run their own backend and connect their own software: tasks over JMAP
  (KPR 0004), SDKs for TypeScript and Flutter, webhooks, a complete administration API;
  the building blocks on PostgreSQL and SQLite alike (KPR 0025); folders kept in step directly between devices, without
  any server (KPR 0012)

## Until stable

The further modules come in this order (see Modules):

1. **WOPI** – editing documents where they are stored, with Collabora Online or ONLYOFFICE Docs.
2. **External key management and DNS automation** – the main key held in an external key store; DNS records for
   mail (DKIM, MTA-STS and others) set through the APIs of DNS providers.
3. **Moving over** – from Microsoft 365 and Google Workspace, including accounts and groups from Active Directory, and
   from any other service over IMAP and, where offered, CalDAV and CardDAV (for example Apple iCloud or GMX).

Alongside:

- the app for desktop and mobile, with end-to-end encryption from its first version (see Apps and protocol)
- hooks that let other systems take part in a decision, and manifests for integrations (see Integrations)
- a provider for OpenTofu on the administration API
- stable data formats and a documented upgrade path between versions
- documentation for operators, including moving over from other systems
- external security audit, results published

## 1.0 – stable

Ready for production, as soon as falkOSS is incorporated and holds the developer accounts the app stores require.
The app for desktop and mobile comes with it, and with it push notifications through Apple and Google – set up by
each operator with their own keys or a relay of their choice; nothing is sent there by default.
falkOSS moves its own email, logins and files to kernoid.

## After 1.0

Without dates and in no fixed order: further integrations, an optional external search index.

# Get Involved

> [!NOTE]
> Shortened from v0.1 "Get Involved". Dropped: the Tolkien quote, sponsor recognition, "certified" partners,
> "serve Europe for generations". kernoid addresses everyone, not only Europe.

kernoid is at its beginning. This is the moment when help shapes the most.

## Developers

kernoid needs people who know or want to learn:

- **Rust** – async, networking, systems programming
- **identity protocols** – OpenID Connect, OAuth 2.0, SAML, SCIM, WebAuthn
- **mail and groupware protocols** – SMTP, IMAP, JMAP, CalDAV, CardDAV
- **distributed systems** – PostgreSQL, object storage, event sourcing
- **apps** – Flutter for desktop and mobile, TypeScript for the web
- **operation** – containers, Kubernetes, security

Every contribution is welcome – code, review, documentation, translations, testing. Contributions are accepted under
the Developer Certificate of Origin.

## Organisations

- **Try it:** test the pre-releases and tell us what is missing for your organisation.
- **Fund it:** donations and grants pay for development; commissioned work goes into the one free release.
- **Offer it:** run kernoid for your customers – the software is the same for everyone.

## Public sector and funders

kernoid is free software for a core every administration needs. Public bodies can fund its development, test it in
pilots and ask for open standards in procurement. Should the Cloud and AI Development Act become law as the European
Commission proposed it, they will be asked to encourage open-source components themselves (see The Problem).

## Contact

- **GitHub:** <https://github.com/kernoid>
- **Website:** <https://kernoid.org>; documentation: <https://kernoid.dev>
- **Email, chat:** **[OPEN]**
- **Publisher:** falkOSS – <https://falkoss.org>

Questions and corrections to this whitepaper are welcome as issues or pull requests in its repository:
<https://github.com/kernoid/whitepaper>.

# Open points

> [!NOTE]
> This section is for the authors and does not appear in the PDF.

- **Sources:** only named footnotes (`[^stalwart]`), each with the date it was checked; a statement without a source
  is marked **OPEN**. v0.1 "References" and its numbered footnotes are dropped. Two footnotes in a row render as one
  number (e.g. "56") – merge them into one.
- **Before publication:** read Collabora's SDK documentation in a browser (blocks
  automated access); falkOSS resolution on kernoid; state of incorporation.
- **Recheck, added 2026-11-13:** the outage of 12 November 2026 against Microsoft's own report (cause, duration – on
  2026-11-13 only press reports and Microsoft's advisory as quoted there); the appeal against the EU–US Data Privacy
  Framework (C-703/25 P according to secondary sources, not checked at the court); the Cloud and AI Development Act
  (the proposal's own text was not read, only the Parliament's summary and a law firm's commentary); where Anthropic
  stores data. The German licence figures come from press reports of a government answer, not from the answer itself.
- **Left out on purpose:** the International Criminal Court's later change of office software; "not compliant with
  the GDPR" for any named product – no decision of an authority or court was found that says so.

[^stalwart]: Stalwart, README of `stalwartlabs/stalwart` (AGPL-3.0 and SELv2), checked 2026-10-22: <https://github.com/stalwartlabs/stalwart>
[^zitadel]: Zitadel, README of `zitadel/zitadel` (AGPL-3.0), checked 2026-10-22: <https://github.com/zitadel/zitadel>
[^stalwart-ee]: Stalwart Enterprise, feature list, checked 2026-10-22: <https://stalw.art/enterprise/>
[^cloud-act]: 18 U.S.C. § 2713, added by the CLOUD Act (Pub. L. 115–141, div. V, 2018), checked 2026-10-22: <https://www.law.cornell.edu/uscode/text/18/2713>
[^icc]: heise online, "Criminal Court: Microsoft's email block a wake-up call for digital sovereignty", 19 May 2025: <https://heise.de/-10387383>; heise online, "Microsoft denies mail blockade at the International Criminal Court", 5 June 2025, checked 2026-10-22: <https://heise.de/-10429628>
[^stalwart-directory]: Stalwart documentation, authentication backends (internal; external LDAP, SQL, OIDC; SCIM provisioning), checked 2026-10-22: <https://stalw.art/docs/auth/backend/overview>
[^authentik-ee]: authentik documentation, enterprise features, checked 2026-10-22: <https://docs.goauthentik.io/enterprise/enterprise-features/>
[^google-senders]: Google Workspace Admin Help, "Email sender guidelines", checked 2026-10-22: <https://support.google.com/a/answer/81126>
[^microsoft-senders]: Microsoft Support, "Fix NDR error 550 5.7.515 in Outlook.com", checked 2026-10-22: <https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com>
[^zitadel-events]: Zitadel documentation, "Event store", checked 2026-10-22: <https://zitadel.com/docs/concepts/eventstore/overview>
[^stalwart-spdx]: Own count of the `SPDX-License-Identifier` lines in the `.rs` files of `stalwartlabs/stalwart`, branch `main`, commit `aa47d8e`, 2026-10-22; licence texts in `LICENSES/`: <https://github.com/stalwartlabs/stalwart/tree/main/LICENSES>
[^stalwart-contributing]: Stalwart, `CONTRIBUTING.md`, checked 2026-10-22: <https://github.com/stalwartlabs/stalwart/blob/main/CONTRIBUTING.md>
[^zitadel-licensing]: Zitadel, `LICENSING.md`, checked 2026-10-22: <https://github.com/zitadel/zitadel/blob/main/LICENSING.md>
[^office-wopi]: Collabora Online, `README.md` (integration with a host via a WOPI URL; MPL-2.0): <https://github.com/CollaboraOnline/online.mirror/blob/main/README.md>; ONLYOFFICE Docs API, "WOPI REST API", checked 2026-10-22: <https://api.onlyoffice.com/docs/docs-api/using-wopi/wopi-rest-api/>
[^jitsi-auth]: Jitsi Meet Handbook, "Self-Hosting Guide – Docker", section Authentication, checked 2026-10-22: <https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-docker/>
[^mas-oidc]: Matrix Authentication Service documentation, "Single sign-on", checked 2026-10-22: <https://element-hq.github.io/matrix-authentication-service/setup/sso.html>
[^sta]: Sovereign Tech Agency, checked 2026-10-22: <https://www.sovereign.tech>
[^nlnet]: NLnet, "Propose a project", checked 2026-10-22: <https://nlnet.nl/propose/>
[^heads-in-clouds]: Fiebig et al., "Heads in the Clouds? Measuring Universities' Migration to Public Clouds", Proceedings on Privacy Enhancing Technologies 2023(2) (MX records of universities), checked 2026-10-22: <https://arxiv.org/abs/2104.09462>
[^reuse]: REUSE Specification, Free Software Foundation Europe, checked 2026-10-22: <https://reuse.software/spec/>
[^outage]: BleepingComputer, "Massive Microsoft 365 outage disrupts Outlook, Teams, Copilot worldwide", 12 November 2026, updated 13 November (Microsoft's advisory MO1550821): <https://www.bleepingcomputer.com/news/microsoft/massive-microsoft-365-outage-disrupts-outlook-teams-copilot-worldwide/>; Al Jazeera, "Microsoft hit by global outages: What happened and why?", 13 November 2026 (countries according to Downdetector, affected bodies, earlier failures, integrations): <https://www.aljazeera.com/news/2026/11/13/microsoft-hit-by-global-outages-what-happened-and-why>; CNBC, "Microsoft apologizes for massive outage that took down Outlook and other 365 services", 12 November 2026, updated 13 November (duration, delayed mail, National Health Service, report announced), all checked 2026-11-13: <https://www.cnbc.com/2026/11/12/microsoft-outage-outlook-aws-google.html>
[^senat]: Sénat (France), committee of inquiry on public procurement, hearing of Microsoft France on 10 June 2025, record – the question concerned data entrusted to Microsoft through the public purchasing agency UGAP; answer in the original: « Non, je ne peux pas le garantir, mais, encore une fois, cela ne s'est encore jamais produit. » (own translation), checked 2026-11-13: <https://www.senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html>
[^dpf]: WilmerHale, "European Court of Justice to Review Challenge to EU-U.S. Data Privacy Framework", 1 December 2025 (Schrems I 2015, Schrems II 2020; General Court, judgment of 3 September 2025 in Latombe v Commission; appeal of 31 October 2025), checked 2026-11-13: <https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework>
[^edps]: European Data Protection Supervisor, press release "European Commission's use of Microsoft 365 infringes data protection law for EU institutions and bodies", 11 March 2024 (decision of 8 March 2024): <https://www.edps.europa.eu/press-publications/press-news/press-releases/2024/european-commissions-use-microsoft-365-infringes-data-protection-law-eu-institutions-and-bodies_en>; press release "European Commission brings use of Microsoft 365 into compliance with data protection rules for EU institutions and bodies", 28 July 2025 (letter of 11 July 2025), checked 2026-11-13: <https://www.edps.europa.eu/press-publications/press-news/press-releases/2025/european-commission-brings-use-microsoft-365-compliance-data-protection-rules-eu-institutions-and-bodies_en>
[^bund-licences]: Stuttgarter Zeitung/AFP, "Bund gibt 2025 über 481 Millionen Euro für Microsoft-Lizenzen aus", 9 February 2026 (answer of the federal government to a written parliamentary question; the group of bodies counted is wider than in earlier answers): <https://www.stuttgarter-zeitung.de/wissen/geld-spielt-offenbar-keine-rolle-bund-gibt-2025-ueber-481-millionen-euro-fuer-microsoft-lizenzen-78971883.html>; heise online, "Microsoft Dependency: Federal Government Pays near 500 Million Euros in One Year", 10 February 2026, checked 2026-11-13: <https://heise.de/-11171050>
[^synergy]: Synergy Research Group, "European Cloud Providers' Local Market Share Now Holds Steady at 15%", 24 July 2025, checked 2026-11-13: <https://www.srgresearch.com/articles/european-cloud-providers-local-market-share-now-holds-steady-at-15>
[^claude-office]: Anthropic, "Introducing Claude Whiteboards, Claude Sheets, and Claude Data", 10 November 2026: <https://claude.com/blog/sheets-whiteboards-data>; quotation: Reworked, "Anthropic Wants to Turn Claude Into an AI Office Suite", 10 November 2026, checked 2026-11-13: <https://www.reworked.co/digital-workplace/anthropic-turns-claude-into-an-ai-office-suite/>
[^anthropic-data]: Anthropic Privacy Center, "Where are your servers located? Do you host your models on EU servers?", dated 15 June 2026 (commercial products; requests may be routed to "select countries in the US, Europe, Asia and Australia"), checked 2026-11-13: <https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers>
[^sh]: heise online, "Schleswig-Holstein's e-mail systems converted to open source", 7 October 2025, checked 2026-11-13: <https://heise.de/-10733737>
[^cada]: European Parliament, Legislative Observatory, procedure 2026/0138(COD), "Cloud and AI Development Act" (Commission proposal of 3 June 2026): <https://oeil.europarl.europa.eu/oeil/en/document-summary?id=1903654>; Jones Day, "European Commission's Proposed Cloud Sovereignty Framework Creates New Compliance Tiers for Software Providers", June 2026 (assurance levels, open-source components, state of the procedure), checked 2026-11-13: <https://www.jonesday.com/en/insights/2026/06/european-commissions-proposed-cloud-sovereignty-framework-creates-new-compliance-tiers-for-software-providers>
[^filenode]: IETF, JMAP working group, "JMAP File Storage extension", `draft-ietf-jmap-filenode` (version 20 of 2 November 2026), checked 2026-11-13: <https://datatracker.ietf.org/doc/draft-ietf-jmap-filenode/>
[^memory-safety]: The Chromium Projects, "Memory safety" (analysis of 912 security bugs of high or critical severity since 2015), checked 2026-11-13: <https://www.chromium.org/Home/chromium-security/memory-safety/>
[^ml-kem]: NIST, FIPS 203, "Module-Lattice-Based Key-Encapsulation Mechanism Standard", 13 August 2024, checked 2026-11-13: <https://csrc.nist.gov/pubs/fips/203/final>
