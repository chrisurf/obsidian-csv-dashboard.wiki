# Your first database

A database in CSV Dashboard is a CSV file: one row per record, one column per field. You can start from a file you already have or create a new one.

## Open a CSV you already have

Copy a CSV file into your vault — a client list exported from a spreadsheet, your price list, a list of bookings — and click it in the file explorer. It opens in the CSV Dashboard view.

CSV Dashboard looks at the column names and values and guesses what each column is: emails become links, dates are shown as dates, amounts as currency, columns with a few repeating values become colored choices. A column such as _Brand_ that holds the IDs of another CSV in the same folder becomes a link to it. See [Automatic detection](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Automatic-detection).

To open a CSV in a particular view, right-click it and select _Open as cards_, _Open as table_ or _Open as form_.

## Create a new database

1. Right-click a folder in the file explorer and select **New database** (or run the command _Create new database_, which uses the folder of the open file).
2. Enter a name, for example _Clients_.
3. Pick a starting point:
   - **Blank** — an ID and a name; add your own fields.
   - **Contacts** — people with email, phone, birthday and photo.
   - **Clients** — brands or companies you work with, with logo, contact person and website.
   - **Offers** — what you sell: services or products with price and picture.
   - **Orders** — who booked what, when, for how much, and whether it's paid.
   - **Requests** — questions from clients, with channel, status and dates.
4. Select **Create** (or press **Enter** in the name box). The new CSV opens as a table.

![The New database dialog with its six templates](https://raw.githubusercontent.com/chrisurf/obsidian-csv-dashboard/main/docs/images/new-database.png)

The templates come with fitting field types: _Email_ is an email field, _Price_ and _Amount_ are currency, _Paid_ and _Active_ are yes/no, _Status_ and _Channel_ are choices you fill as you go. If a file with that name already exists, a number is added, such as _Clients 2_.

## Add a record

Select the **+** button at the top right. A new, empty form opens. Fill it in — the record is saved as soon as all required fields are valid. See [Form view](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Form-view).

A database without records shows _No records yet_ and a button that adds the first one.

## Find your way around

Every database has the same buttons at the top:

![The toolbar of a database with seven numbered buttons](https://raw.githubusercontent.com/chrisurf/obsidian-csv-dashboard/main/docs/images/tour-toolbar.png)

1. **Card, Table, Form** — three ways to look at the same records. **Card** shows one record as a clean profile, **Table** shows all of them, **Form** is for typing.
2. **Undo and redo** — take back any change. See [Undo changes](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Undo-changes).
3. **Search** — find a record by any word in it. See [Search and navigation](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Search-and-navigation).
4. **Filter** — show only some records, such as the unpaid ones. See [Filter records](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Filter-records).
5. **Configure fields** — rename fields, change their type, add rules. See below.
6. **+** — add a new record.
7. **Segments** — saved parts of the table, such as _Open deals_. See [Table views](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Table-views).

Which view a database opens in first is a [setting](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Settings). Obsidian remembers the view and the record of every open tab.

## Tidy up the fields

Select **Configure fields** (the sliders icon) to rename fields, change their type, decide where they are shown and add rules such as _required_. Nothing is written until you select **Save**. See [Configure fields](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Configure-fields).

## Where everything is stored

In the CSV file itself. When CSV Dashboard saves the file, it adds one line at the top that holds the field types, the form layout and the relations, so the database travels with the file. [Your data stays a CSV](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Your-data-stays-a-CSV) explains the details.

Next: look around [the sample vault](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/The-sample-vault-Mias-Kitchen), where four databases are already linked — or set up your own, one task at a time, in [Step by step](https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Step-by-step).

---

<table><tr>
<td align="left">← Previous<br><a href="https://github.com/chrisurf/obsidian-csv-dashboard/wiki/Install-CSV-Dashboard"><b>Install CSV Dashboard</b></a></td>
<td align="right">Next →<br><a href="https://github.com/chrisurf/obsidian-csv-dashboard/wiki/The-sample-vault-Mias-Kitchen"><b>The sample vault: Mia's Kitchen</b></a></td>
</tr></table>
