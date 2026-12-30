---
title: kernoid
subtitle: One core for mail, identity and files – and everything built on it
version: 0.6
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.4) is in this repository's history; what it said about architecture,
> components, integrations and the way ahead is in the main repository (docs/design.md, docs/roadmap.md). Notes like this
> one and the section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified
> yet are marked **OPEN**.

*This paper says why kernoid exists and what it wants to become. What it can do today is in the [main
repository](https://github.com/kernoid/kernoid).*

## 1. The problem

On the first day in a new job, somebody hands you a slip of paper with an email address and a password. From then on
almost everything goes through these two: the calendar, the shared folders, the payroll, the holiday request, the
colleagues' phone numbers. On the last day somebody switches them off, and all of it is gone at once.

That address and that login are the core of an organisation's IT. They are so ordinary that hardly anyone asks where
they are kept. In many organisations the answer is: with Microsoft or Google. This paper is about why that matters, and
why it is so hard to answer differently.

### Whoever runs the core holds the keys

Every other service hangs on two things: the **login**, which opens all the applications connected to it, and the
**email address**, to which every other account sends its password resets. Whoever operates mail and identity can let
people in and lock them out, everywhere at once.

For providers based in the United States, the law says whom they have to answer to. They must hand over data on request
"regardless of whether such communication, record, or other information is located within or outside of the United
States" [1]. A data centre in Europe does not change that. In June 2025 a committee of the French Senate asked
Microsoft's director of public and legal affairs in France, under oath, whether the data of French citizens would never
be passed on to the US government without the agreement of the French authorities. The answer: no, that could not be
guaranteed, but it had never happened so far [2].

A month earlier it had become known that the chief prosecutor of the International Criminal Court had lost access to a
Microsoft email account after the United States had sanctioned the court. Microsoft says that it never ended its
services to the court itself, and did not want to comment on the exact circumstances [3]. Whatever happened in
detail: an organisation that does not run its core does not decide alone who keeps access to it.

Whether such services may be used at all has kept courts and authorities busy for more than ten years. Two agreements
on sending personal data to the United States have been struck down, and the third is being contested [4]. Even the
European Commission was found in 2024 to have broken data protection rules in its use of Microsoft 365, and it took
until July 2025 to put that right [5]. A town hall or a school has little chance of judging this alone.

### When one provider stops, everyone stops

On 12 November 2026 Microsoft 365 failed worldwide, for almost 24 hours. The cause was a fault in an update that had
been running unnoticed for months. Together with maintenance, a detour of traffic and the busiest hours of the day in
North America, it brought down one server after another, until every region was affected [6]. Reports came in from
74 countries and territories [7]. Many people could not open their mailboxes, and mail arrived late. Teams,
SharePoint and Copilot were hit too, because parts of them rely on the mail system [8]. It was a lesson in
what a core is.

Running the core oneself does not prevent failures. Servers fail everywhere. It changes what a failure is. When one
worldwide service stops, organisations in dozens of countries stop in the same hour, and their administrators can do
little but wait. When an organisation's own system stops, it stops alone. The organisation, or the operator it has
chosen, decides beforehand what to spend on preventing that, and afterwards how to recover: from its backup, on other
machines, with another provider.

### The dependency grows

Left alone, it does not shrink. The German federal administration paid 274.1 million euros for Microsoft licences in
2023, 347.7 million in 2024 and 481.4 million in 2025 [9]. In Europe's cloud market the share of European providers
fell from 29 per cent in 2017 to 15 per cent in 2022 and has stayed there; Amazon, Microsoft and Google together hold 70
per cent [10].

And new layers are being built on top. An assistant that is to summarise the week, prepare a meeting or answer a
customer is only as useful as the mail, the calendars and the files it may read. With every such layer the core becomes
more valuable, and the question of who runs it more important.

### Everyone faces the same questions

It is not only a matter for large organisations. A family that wants its mailbox and its photos under its own name, a
school, a workshop with thirty people: they all need the same few things, and they all face the same questions. Who
gets an address? Who may see what? Where is the backup? What happens when somebody leaves? Each of them answers these
anew, or leaves the answer to one of the large providers.

### Leaving is work

Some do leave. The German state of Schleswig-Holstein moved the mail of its administration from Microsoft Exchange and
Outlook to Open-Xchange and Thunderbird: more than 40,000 mailboxes with well over 100 million mails and calendar
entries, in six months, finished in October 2025. "We want to become independent of large tech companies," said the
minister responsible, who had also had to admit errors along the way in a letter to all employees, after complaints
about downtime and delayed mail. The replacement for SharePoint is a project of its own, with a different program:
Nextcloud [11].

So it can be done. But why is it so much work, when there has been good free software for each part for decades? Because
the parts are separate, and somebody has to hold them together. That is the problem kernoid takes on.

## 2. How it came to this

Email began as something nobody owned. The *Simple Mail Transfer Protocol* of August 1982 describes how one computer
hands a message to another, in a document that anyone can read and build from [12]. There was no centre. Whoever ran
a mail server was a full member, a university as much as a company, and to this day anyone can write to anyone,
whichever provider they use.

Then the servers became many, and each had its own list of people. The remedy was a directory: one place that knows who
belongs to the organisation, and that all the others ask. A lightweight way of asking it was published in 1993; it was
called LDAP, and it is still in use today [13]. The habit of keeping people in one system and their mail in another
is that old.

Files and calendars followed the same path. WebDAV, a standard for keeping files on a server, appeared in 1999, and
CalDAV, one for calendars, in 2007 [14]. Each was open, each was good, and each arrived by itself.

Running all this took knowledge, time and nerves, and in the 2000s an offer appeared that was hard to refuse. In August
2006 Google launched email, calendar and chat for whole organisations, "without the hassle of installing and maintaining
software or hardware" [15]. In June 2011 Microsoft followed with Office 365, which put its mail server, its file
storage and its office programs into one subscription [16]. One account opened everything. That was, and is, a real
achievement: not a list of functions, but the fact that the parts belong together.

Many accepted. A study of universities found that those in the United States, the United Kingdom and the Netherlands
often hand core functions to the cloud and did so long before the pandemic, while those in Germany, France, Austria and
Switzerland had moved only to a limited extent [17]. It is not a law of nature, then. It depends on habits and on
what people think an institution should do for itself.

Free software did not stand still in the meantime. Mail servers became better, and identity became a field of its own:
in February 2014 *OpenID Connect* was published, the standard by which one login opens many applications [18]. But
the free programs grew up one by one, each made by people who knew one thing very well. Every one of them brought its
own accounts, because it could not know what would stand next to it. What the large providers sold as one thing
remained, in the free world, a construction kit.

So hardly any of the single questions is still open. For almost every one there is a standard, and a free program that
follows it. What has not been answered in the open is how they become one.

## 3. What there is today

**Microsoft 365 and Google Workspace** set the standard for how it should feel. One account, one place to manage it,
nothing to install. Large teams look after them, larger than nearly any organisation could afford for itself. What they
cannot offer is what the first chapter is about: a system that the organisation can run itself, look into, or take to
another operator.

**Stalwart** is a mail and collaboration server under a free licence, written in Rust, with all the protocols that
matter: mail, calendars, contacts and files [19]. It shows how good free mail software can be. It can keep the
accounts itself, or take them from a directory or an identity provider. Its documentation describes with care what that
second way costs: every account is then also stored on the mail server; two-factor login and passkeys work only with its
own directory; and with an identity provider connected over OpenID Connect alone, mail to somebody who has never signed
in is rejected [20]. The cure is to let the identity provider push its accounts over, and that function is
part of the paid edition, as are separate tenants with an identity system of their own [21].

Of all these programs it is the closest to our idea: with its own accounts, it can also sign people in to other
applications [22]. Whoever needs mail first and a login beside it is well served. We start from the other end, from
the person and what they may do in every program, and mail is one part of that.

**Zitadel** and **Keycloak** are identity providers: one login for many applications, with a second factor and the
common standards. Zitadel was thought out for many organisations side by side and records every change as an event that
stays [23]. Keycloak can be put in front of an existing directory [24]. Both do their job well. Mail is not
that job: whoever runs them needs a mailbox from somewhere else. **authentik**, a third one, keeps a number of functions
for its enterprise edition, among them the synchronisation of people to Google Workspace and Microsoft Entra ID and the
detailed audit log [25].

**Nextcloud** is for many the first step out of the large clouds: files, calendars, contacts and much more, on a server
of one's own. Its mail is a program for reading and writing. It works with existing mail servers [26], and one
of those has to be there.

**YunoHost** is made for friends, associations and small companies. It turns a computer into a server on which one
installs mail, files and many other programs with little technical knowledge [27], and one login opens those that
support it [28]. It makes the construction kit much easier to use. Inside, it remains one: each program has to be
connected in its own way.

**openDesk** comes closest to a whole. It was put together for public administration and joins proven programs under one
portal: Open-Xchange for mail and calendars, Nextcloud for files, Element for chat, Nubus for identity [29]. For
somebody who needs a complete workplace soon, it is a serious answer. How it holds together can be read in its
description of the architecture. People are kept in a directory; a connector of its own carries them over to the mail
program; the file service reads the groups twice a day, the wiki once a night, the project management every hour
[30].

That is no carelessness. It is how separate systems are joined, and it follows from joining them:

- **A person exists several times.** Every copy has to be created, changed and removed. If one connection fails,
  somebody who left keeps a working mailbox, or a new colleague has none.
- **Rights live in several places.** Who may read the shared mailbox, who may open the folder, who is an administrator:
  each system has its own answer.
- **The work multiplies.** Several administrations, several updates, several backups, several logs to look through when
  something goes wrong.

Large organisations have people for this. A town with two administrators, a school, a club or a medical practice does
not. For them the honest choice today is between a core that is easy and belongs to somebody else, and one that is their
own and takes up their evenings.

### And mail has to arrive

There is one more hurdle. A mail server can be set up without a mistake, and its messages still land in the spam folder.
The large mailbox providers set the rules. Since February 2024 Google has required every sender to prove their domain,
to have correct entries in the address system of the internet and to encrypt the connection; whoever sends a lot must do
more [31]. These are sensible rules against abuse. But they are many, they are spread over several places, and a
new server's address has no history that anyone would trust. More than one attempt to leave ends here.

## 4. The idea

**A mailbox, a login and the owner of a file are the same person. So they should be the same account.**

That sentence is the whole idea. It asks for no better connection between the systems; it asks why there have to be
several. If mail, identity, calendars, contacts and files are made as one system with one notion of a person, there is
nothing to synchronise. An account is created once. A group is at the same time the mailing list and the one that is
given the folder. When somebody leaves, one step ends the login, the mailbox and the access to the files, and no night
has to pass before everyone knows.

Nothing in this is new. How a letter crosses the internet, how somebody logs in, how a file is stored: these questions
were answered long ago, in open standards and in good programs. What is missing is one place where the answers fit
together. kernoid is therefore unspectacular on purpose. It does not want to invent the next big thing, but to do the
ordinary things properly, once, so that nobody has to begin with them again.

Why build anew what exists? Because a common account cannot be glued in between afterwards. This has a price: older
programs have met decades of special cases, and kernoid has to earn that experience first.

The questions are the same for a family, a school and a company with three hundred people. The answers need not be:
one wants to administer nothing at all, another gets a hundred new pupils every summer, the third has to prove who was
allowed to do what. The foundation is the same, and what stands on it may differ.

These are the principles by which kernoid is built:

- **One system, little beneath it.** One program to install, to update, to back up. Below it a database and a place for
  the content, nothing else. Everything that has to run beside it is something that can fail and that somebody has to
  understand.
- **Open in both directions.** Mail, calendars, contacts, files and logins speak the open standards, so existing
  programs keep working. The same standards that bring an organisation's data in take it out again. A way out that works
  is part of the design, for kernoid itself too.
- **The core, and only the core.** kernoid builds where being joined is the problem. Writing documents, video, chat: for
  these there is good free software, and it works well when it logs in through a common core. kernoid does not want to
  be an office suite.
- **Readable by as few as possible.** Content is encrypted before it is handed to a storage provider, who then sees
  only sealed data. Where people want it, only they can read it, and the operator cannot either. This has a price:
  what a server cannot read, it cannot search or show in other programs. And it has a limit: whoever reads in the
  browser trusts the program that the operator's server delivers; an app installed on the device does not have this
  gap. That is why it is a choice, and one that is explained.
- **Every decision on record.** Who created an account, granted a right or changed a rule is not written into a log
  alongside. The record of changes *is* the state. So it cannot be forgotten or left incomplete.
- **Help with the hard part.** kernoid should check by itself what mail needs in order to arrive, and say in plain words
  what is missing. It cannot create trust in a new address. It can make sure that nothing else stands in the way.
- **Made to be built on.** What kernoid needs for itself, other programs should be able to use. The next chapter is
  about this.

The idea did not come out of nowhere. Stalwart had shown that a mail server can be modern, and Zitadel how to think
about identity for many organisations at once. kernoid began with parts of the one and still follows concepts of the
other. It has since been written anew from the public specifications, and says by name what it owes to both [32].

What speaks against one system? That a fault can affect more at once, and that nobody is as good at everything as five
specialists are at five things. Both are true. The answer to the first is care: tests, review from outside, a system
that can run on several machines. The answer to the second is restraint, because a core that wants to do everything
would be the next thing one cannot get away from. And whoever already has a good mail server or identity provider should
be able to use just the part they lack.

## 5. A foundation for other programs

Take a club's bookkeeping, a document archive, a choir's sheet music. These programs seem to have nothing in common. But
as soon as a second person is to use one of them, the same questions come up. Who is this? What may they see? What
happens when two people change the same thing, one of them on a train without a connection? Who can read it along the way?
How does somebody get everything out again, and how is it deleted when the law asks for it?

None of these questions is about bookkeeping or music, and yet the answers are a large part of the work. They are also
the part where mistakes hurt most: a forgotten check lets a stranger in, and encryption that is nearly right is wrong. A
small project answers them as well as it can, beside what it actually wanted to do. The next one starts again from the
beginning.

A core that has to solve all this for itself can solve it for others, too. That is why kernoid is meant to be not only a
system to run, but also a **foundation to build on**. What it needs itself, it makes in parts that others can take:
accounts and logins, rights, encryption, synchronisation, search, and the evidence of who did what.

### With a server, or without one

Building on kernoid must not mean that everyone needs a kernoid server. Whoever keeps accounts for a choir at the kitchen
table does not want to run a data centre. A program should be able to work in the way that suits it:

- **With a server,** where an organisation already has one. The program takes its accounts and groups from there, and a
  new colleague can use it on the first morning without anybody having set up anything twice.
- **With a relay.** The data is on the devices of those who work with it. In between there is only a kind of post office,
  which passes on sealed letters and can read none of them.
- **With nothing at all,** on a single computer, or between two in the same room.

Nobody should have to decide this for good on the first day. What begins alone on a laptop may later be shared, and the
program remains the same.

The thought behind it has a name. In 2019 four authors around the research group Ink & Switch called it *local-first*: the
data belongs on the devices of the people whose data it is, and working together must not cost them that ownership [33].
We think that this should be the easy way for a programmer, and not the one for which one needs a doctorate in
cryptography.

### What an organisation gains

Programs on a common foundation know the same people. One place says who belongs to the choir's committee, and the
archive, the accounts and the sheet music go by it. When somebody leaves, they leave everywhere. What the fourth chapter
promises for mail and files then holds for programs that kernoid's makers have never heard of.

### What it costs

A common foundation is also a common risk. A mistake in it is a mistake in everything above it, and a change below can
break what stands on top. So the parts have to be small enough to be understood one by one, described in open
specifications, and tested harder than an ordinary program. And whoever takes only a part gives something up: with a
login from kernoid and mail from elsewhere there are two systems again, and what lies between them has to be looked
after.

Nor can a foundation be thought up at a desk. The other projects of falkOSS build on it and are its first test: a document
archive, bookkeeping, a home for source code, a cloud. What several of them need belongs in the foundation. What only one
of them needs stays there. That is how the core remains a core.

## 6. The vision

A town of eight thousand people has two administrators. On Monday a new colleague starts at the registry office. One of
the two enters a name and chooses a group. That is all. The mailbox is there, the calendar of the registry office, the
folder, the login for the specialist software. When the colleague moves on three years later, it is one step again, and
it can be shown afterwards that nothing was left open.

On another morning something is broken. It is broken in this town and not in seventy countries, and the administrators
know where the backup is. If they no longer want to run the system themselves, they hand it to a provider in the region.
If they are unhappy with the provider, they go to the next one with the same software and the same data. Nobody has to
learn a new program for it, and nobody has to ask the old provider for permission.

The sports club uses the same system, on a small computer or with somebody who runs it for twenty clubs. The treasurer's
address belongs to the office and not to the person, and is passed on with it. The members' list is not lying in
anybody's private mailbox.

At the school a hundred children start after the summer holidays, and a hundred others have left. The office takes the
list it keeps anyway. On the first day everyone has a login, and each class its folder and its calendar. Nobody has
spent the last week of the holidays typing in names, and none of those who left can still open the class folder.

A company with three hundred people is asked by an auditor who had access to the payroll in March, and who had decided
that. Somebody looks it up and answers the same afternoon. No one has to piece it together from the logs of five
systems.

A counselling centre writes to people who are afraid. What they write can be read by those two and by nobody else, not
even by whoever operates the server. Those who have no key of their own open the message through a link, with a
password agreed beforehand. That the two have written to each other can still be seen from outside, and the centre
tells them so. Nobody there had to learn anything about cryptography for that.

And a family has a mailbox, a calendar and its photos under its own name, on an address that it keeps, even when it
changes the provider.

Somewhere else, two people write a program: for bookkeeping, for a document archive, for a choir's sheet music. They do
not begin with a login page and a table of users. They take the core, or a part of it, and start with what they actually
wanted to make. This is how the other projects of falkOSS are meant to grow, and it is open to everyone else in the same
way. An organisation that uses several such programs has one account for all of them, and one place to say who may do
what.

That is the aim: **that running one's own core becomes as ordinary as having one's own front door key**. Not everyone
has to be a locksmith for that. One may give the key to somebody trustworthy, and take it back. What counts is that it
is one's own.

If it succeeds, the large providers will still exist, and for many they will be the right choice. But it will be a
choice, because the other path will no longer be a project of years.

## 7. Why free and open

One could make such a system and sell it. It would be better than nothing, and it would be the same problem with a
different name: a core that belongs to somebody else. The question from the first chapter, who holds the keys, has a
good answer only if nobody can take the software away again. That is what a free licence means. Anyone may run kernoid,
study it, change it and pass it on, today and when its makers no longer exist.

There is a second reason. kernoid wants to answer, in one place, questions that everyone faces. That only makes sense
if everyone may use the answer. What has been solved once should stay solved, for the next school as well as for the
next program.

For the server the licence is the AGPL-3.0-or-later. Whoever changes kernoid and offers it to others as a service has to
share the changes, so that nobody can turn the common core into a closed one. The building blocks for apps and other
programs are under the MIT licence: anyone may use them, for any program. The specifications are open too, so that
nobody depends on kernoid's own apps. And nobody is given rights to the code that others do not have: contributors sign
no agreement that hands over more than the licence does.

**Everything is included.** There is one edition. Logging in across applications, automatic accounts, many organisations
in one installation, the audit log: in several projects these are the reasons to pay for the larger edition, and that is
a legitimate way of earning a living. But they are the very functions that turn parts into a core. A school needs them
as much as a corporation. So kernoid holds nothing back. Money may be earned with work: running it, supporting it,
developing what somebody needs, which then belongs to everyone.

**There is no telemetry.** A system that knows an organisation's letters and logins has nothing to report to anyone. And
because the source is open, one does not have to believe this sentence. One can check it.

There is public interest in this as well. In June 2026 the European Commission proposed a law on cloud and AI that is
meant, among other things, to reduce dependencies on critical technologies and to give public buyers a common framework
[34]. Whatever becomes of it, a rule can only ask for independence. Somebody has to build what one can be independent
with.

kernoid is published by [falkOSS](https://falkoss.org), which is being founded to work for the common good and
measures itself against its [manifesto](https://github.com/falkoss/manifesto): free, self-determined, private, not for
sale. falkOSS looks after the name. The core belongs to those who use it.

## 8. The name

```
KERNo + ID → kernoid
```

*Kern* is German for core, and *kerno* is Esperanto for it [35]. The *id* stands for identity, for the one person
around whom everything else is arranged. In the wordmark `kern0id` one can read both, *kerno* and *kern*, each
followed by *id*. And whoever knows OpenID Connect, the protocol by which kernoid logs people in, will find its *oid*
at the end of the name.

The 0 is not there by chance either. The mark, `>0<`, even points at it from both sides. In mathematics, the kernel of
a linear map is everything that the map sends to zero. If that is 0 alone, the map is injective: what was different
before is different afterwards, and no two things become one. That is not a bad motto for a system that has to tell
people apart. And *kernoid* is spoken like *monoid*, another word from algebra.

The name says what kernoid wants to be: not the whole fruit, but the core from which something can grow.

## Sources

Web pages retrieved on 2026-12-29 and 2026-12-30.

[1] 18 U.S.C. § 2713, added by the CLOUD Act (2018). <https://www.law.cornell.edu/uscode/text/18/2713>

[2] Sénat (France), committee of inquiry on public procurement, hearing of Microsoft France on 10 June 2025, record (in
French; the question concerned data entrusted to Microsoft through the public purchasing agency UGAP).
<https://www.senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html>

[3] heise online, *Criminal Court: Microsoft's email block a wake-up call for digital sovereignty*, May 2025, and
*Microsoft denies mail blockade at the International Criminal Court*, 5 June 2025. <https://heise.de/-10387383>,
<https://heise.de/-10429628>

[4] WilmerHale, *European Court of Justice to Review Challenge to EU-U.S. Data Privacy Framework*, 1 December 2025.
<https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework>

[5] European Data Protection Supervisor, press releases of 11 March 2024 and 28 July 2025 on the European Commission's
use of Microsoft 365.
<https://www.edps.europa.eu/press-publications/press-news/press-releases/2024/european-commissions-use-microsoft-365-infringes-data-protection-law-eu-institutions-and-bodies_en>,
<https://www.edps.europa.eu/press-publications/press-news/press-releases/2025/european-commission-brings-use-microsoft-365-compliance-data-protection-rules-eu-institutions-and-bodies_en>

[6] On Microsoft's final report of 20 November 2026: IT-Connect, *Microsoft 365 Outage: Some Emails Were Never
Delivered, Microsoft Announces Fixes*,
<https://www.it-connect.tech/microsoft-365-outage-some-emails-were-never-delivered-microsoft-announces-fixes/>; NeoTeo,
*Microsoft 365 outage: what the final report found*, 28 November 2026,
<https://www.neoteo.com/en/microsoft-365-outage-what-the-final-report-found>

[7] Al Jazeera, *Microsoft hit by global outages: What happened and why?*, 13 November 2026.
<https://www.aljazeera.com/news/2026/11/13/microsoft-hit-by-global-outages-what-happened-and-why>

[8] TechPowerUp, *Microsoft Explains Last Week's 365 Outage*, 16 November 2026.
<https://www.techpowerup.com/354904/microsoft-explains-last-weeks-365-outage>

[9] heise online, *Microsoft Dependency: Federal Government Pays near 500 Million Euros in One Year*, February 2026.
<https://heise.de/-11171050>

[10] Synergy Research Group, *European Cloud Providers' Local Market Share Now Holds Steady at 15%*, 24 July 2025.
<https://www.srgresearch.com/articles/european-cloud-providers-local-market-share-now-holds-steady-at-15>

[11] heise online, *Schleswig-Holstein's e-mail systems converted to open source*, October 2025.
<https://heise.de/-10733737>

[12] RFC 821, *Simple Mail Transfer Protocol*, August 1982. <https://www.rfc-editor.org/rfc/rfc821.html>

[13] RFC 1487, *X.500 Lightweight Directory Access Protocol*, July 1993. <https://www.rfc-editor.org/rfc/rfc1487.html>

[14] RFC 2518, *HTTP Extensions for Distributed Authoring – WEBDAV*, February 1999, and RFC 4791, *Calendaring Extensions
to WebDAV (CalDAV)*, March 2007. <https://www.rfc-editor.org/rfc/rfc2518.html>,
<https://www.rfc-editor.org/rfc/rfc4791.html>

[15] Google, *Google Launches Hosted Communications Services*, press release, 28 August 2006.
<https://googlepress.blogspot.com/2006/08/google-launches-hosted-communications_28.html>

[16] Microsoft, *Microsoft Launches Office 365 Globally*, 28 June 2011.
<https://news.microsoft.com/source/2011/06/28/microsoft-launches-office-365-globally/>

[17] Fiebig et al., *Heads in the Clouds? Measuring Universities' Migration to Public Clouds*, Proceedings on Privacy
Enhancing Technologies 2023(2), abstract. <https://arxiv.org/abs/2104.09462>

[18] OpenID Foundation, *The OpenID Foundation Launches the OpenID Connect Standard*, 26 February 2014.
<https://openid.net/the-openid-foundation-launches-the-openid-connect-standard/>

[19] Stalwart, README. <https://github.com/stalwartlabs/stalwart>

[20] Stalwart, documentation, directories. <https://stalw.art/docs/auth/directories/>

[21] Stalwart, Enterprise edition, features. <https://stalw.art/enterprise/>

[22] Stalwart, documentation, OpenID Connect provider. <https://stalw.art/docs/auth/oauth/openid-connect/>

[23] Zitadel, README. <https://github.com/zitadel/zitadel>

[24] Keycloak, start page (single sign-on, user federation, standard protocols). <https://www.keycloak.org/>

[25] authentik, documentation, enterprise features. <https://docs.goauthentik.io/enterprise/enterprise-features/>

[26] Nextcloud, Groupware. <https://nextcloud.com/groupware/>

[27] YunoHost, start page. <https://yunohost.org/>

[28] YunoHost, documentation, *SSO/LDAP integration*.
<https://doc.yunohost.org/en/dev/packaging/advanced/sso_ldap_integration>

[29] openDesk, product page. <https://www.opendesk.eu/en/product>

[30] openDesk, documentation, architecture (LDAP group synchronization, provisioning).
<https://gitlab.opencode.de/bmi/opendesk/deployment/opendesk/-/blob/main/docs/architecture.md>

[31] Google, *Email sender guidelines*. <https://support.google.com/a/answer/81126>

[32] kernoid, credits. <https://github.com/kernoid/kernoid/blob/main/CREDITS.md>

[33] Kleppmann, Wiggins, van Hardenberg, McGranaghan, *Local-first software: You own your data, in spite of the cloud*,
Ink & Switch, April 2019. <https://www.inkandswitch.com/essay/local-first/>

[34] European Parliament, Legislative Observatory, procedure 2026/0138(COD), *Cloud and AI Development Act*, summary of
the proposal of 3 June 2026. <https://oeil.europarl.europa.eu/oeil/en/document-summary?id=1903654>

[35] Reta Vortaro, *kern/o*. <https://www.reta-vortaro.de/revo/art/kern.html>

---

## Open points

- OPEN: the appeal against the EU–US Data Privacy Framework (C-703/25 P): no judgment was found on 2026-12-30; the
  register of the court itself was not read.
- OPEN: Microsoft's final report on the outage of 12 November 2026 lies in the Microsoft 365 admin center and was not
  read; the text rests on two articles about it. Early reports gave a longer duration than the report's 24 hours.
- OPEN: the text of the proposed Cloud and AI Development Act was not read, only the Parliament's summary. The former
  version's statements on four levels of assurance and on open-source components were left out: their source could no
  longer be opened.
- OPEN: openDesk's description of its architecture announces accounts over SCIM; whether that is there by now is not
  known. The statement above rests on the description as it stood.
- OPEN: the German licence figures come from a press report on a government answer, not from the answer itself.
- OPEN: an external review of kernoid's security; the vision above depends on it.
- Left out on purpose: the International Criminal Court's later change of office software; "not compliant with the GDPR"
  for any named product, because no decision was found that says so.
