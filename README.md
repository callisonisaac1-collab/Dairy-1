# Dairy Task Log

A simple, single-page app for tracking dairy farm jobs and when they were last done.

## Use it

Open `index.html` in any browser (phone or desktop). No install or server needed.
To use it from your phone, enable **GitHub Pages** for this repo (Settings → Pages → deploy from branch) and open the link.

## Features

- **✓ Done now**: logs the task as done right now, in one tap.
- **Log…**: records a different date/time, who did it, and a note.
- **Repeat every N days**: each task shows *Overdue*, *Due today*, *Due in Xd* or *Never done*.
- Overdue tasks sort to the top. You can filter by status, category or search.
- **History** for each task, with the option to remove entries logged by mistake.
- Add, edit and delete tasks. It comes with common dairy jobs to start from.
- **Export / Import backup** as a JSON file.

Data is stored in your browser (localStorage). Each device keeps its own copy, so use Export/Import to move data between devices.

## Shared hosted version

`shared/dairy-task-log.html` is the shared version, hosted on claude.ai. The whole team uses one board, saved in a shared database and updated live. Each log entry records who did the task. Share it from the page's Share menu, and give people **Contributor** access so they can log tasks. An English/Español switch in the header changes the language for each person.

## Semen tank

`shared/semen-tank.html` is a separate shared page, also hosted on claude.ai, for the semen inventory. The team taps **1 for heifer** or **1 for cow** for each straw used, and adds deliveries and tank counts. Days left, run-out dates and what to order update every day. A chart shows straws used by day, week or month, split into sexed, Angus/beef and conventional, for all animals, heifers or cows. It has the same English/Español switch. Give people **Contributor** access so they can log straws.

The **Reproduction** tab lists animals to preg check and due to calve, with the 21-day pregnancy rate and conception rate, which can be sorted by times bred. Breedings come from straws taken out with an animal number, so they are entered once. **Add animals** takes a pasted list (number, last calving, last breeding, P if pregnant). It uses 60 days in milk before a cow counts in the pregnancy rate, preg check from 32 days and 280 days to calving.

**Import from DairyComp** reads a report saved as CSV, either an events list (`EVENTS ID LACT FDAT RPRO BDAT \2SI`) or one line per cow (`LIST ID LACT FDAT HDAT TBRD LSIR RPRO BDAT`). Columns are found by name and can be corrected. Breedings by a bull in the tank take a straw out if they are dated after that bull's last tank count. Importing the same file again adds nothing twice, and nothing is written to DairyComp.

**Automatic import** runs in the installed desktop app (Share menu, Install as app) on the computer that has DairyComp. It looks in one folder every 10 minutes and imports each new CSV report. It needs the app left open and the full-access permission, which Claude asks for again after each page update. DairyComp must save the report there, by hand or with the MyDC Process Scheduler.

The **Months** tab compares any two months for every semen and reproduction number, with the change and a 12-month chart. One button compares with the month before, another with the same month last year (the chart then pairs each month with the year before). If the current month is not over, the same days of both months are compared.

**First breeding goals** start at 70 to 80 days in milk for cows and 13 to 15 months of age for heifers, and can be changed on the Reproduction tab. It shows how many were first bred on goal, and conception by days in milk or age. Heifer age needs the birth date (`BDAT`) from DairyComp. The Months tab shows these too.

**Fresh cows** (Months tab) flags months when more cows calved than usual (20% over the average, or your own number), compares how those cows did with cows from normal months, and checks whether they explain a month when cow conception dropped.
