# How it fits together

Before you set anything up, it helps to know the five ideas CSV Dashboard is built on. None of them is new if you have used a spreadsheet.

## The five ideas

| Idea          | What it is                                                                     | In Mia's Kitchen                                                |
| ------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| **Database**  | One CSV file in your vault.                                                    | `Brands.csv`, `Collaborations.csv`                              |
| **Record**    | One row of the file: one thing, one person, one booking.                       | The brand _Bloom Oat Drinks_                                    |
| **Field**     | One column, with a type: text, date, currency, choice …                        | _Email_ (email), _Fee_ (currency), _Status_ (choice)            |
| **Relation**  | A field that points to a record of another database, by its ID.                | A collaboration's _Brand_ is `1` — that's _Bloom Oat Drinks_    |
| **Dashboard** | A Markdown note that shows tiles, numbers, charts and lists of your databases. | `Dashboard.md`: earned this year, open messages, the next posts |

Everything you configure — field types, the form layout, relations, segments — is written into the CSV file itself, in one hidden line at the top. There's no extra database and nothing to sync: move or copy the file, and its setup goes with it. See [Your data stays a CSV](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Your-data-stays-a-CSV).

## One database per kind of thing

The most important decision comes before the first click: **which databases do you need?** The rule is simple — one database for each _kind_ of thing you keep track of.

Mia keeps four:

- **Brands** — who pays her.
- **Packages** — what she sells.
- **Collaborations** — who booked what: one row per deal.
- **Messages** — questions from brands.

A brand's collaborations are **not** columns in _Brands_ (_Deal 1_, _Deal 2_, _Deal 3_ …). They are records of their own, in _Collaborations_, and each one points back to its brand. That way a brand can have any number of deals, and every deal has its own status, date and fee.

**Ask yourself:** _Is it one thing with its own details?_ Then it's a record. _Can there be many of it?_ Then it's a database of its own, linked to the other one.

## Which side holds the link

A link is stored on **one side only** — in the database where each record has **one** of the other:

```
Brands  ◄──────  Collaborations  ──────►  Packages
 (one)    Brand       (many)      Package    (one)
```

- A collaboration has **one** brand; a brand has **many** collaborations. So the _Brand_ field goes into _Collaborations_.
- A message is about **one** brand and maybe **one** collaboration. So _Brand_ and _Collaboration_ go into _Messages_.

You never need a second field on the other side. A brand's card lists its collaborations and messages by itself — the link works both ways. [Link two databases](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Link-two-databases) shows how to set it up.

Can a record have **several** of the other? A collaboration that covers two packages, a book with two authors? Then turn on **Link to several records** for the relation. When the link itself has details — a date, a fee, a status — make it a database of its own, like _Collaborations_ between _Brands_ and _Packages_.

## Keep the files together

Put the databases that belong together into **one folder**, with their dashboard: `Mia's Kitchen/Brands.csv`, `…/Collaborations.csv`, `…/Dashboard.md`. CSV Dashboard then finds relations by itself, and _Create dashboard_ takes the whole folder at once. Relations to [other folders](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Relations#databases-in-other-folders) work too, when a list such as your contacts is shared by several projects.

## What comes next

1. [Set up a database](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Set-up-a-database) — fields, names, rules and the form.
2. [Link two databases](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Link-two-databases) — the relation, from both sides.
3. [Build a dashboard](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Build-a-dashboard) — your numbers at a glance.
4. [Everyday work](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Everyday-work) — add, find, change and undo.

---

<table><tr>
<td align="left">← Previous<br><a href="https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Step-by-step"><b>Step by step</b></a></td>
<td align="right">Next →<br><a href="https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Set-up-a-database"><b>Set up a database</b></a></td>
</tr></table>
