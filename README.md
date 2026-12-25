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

`shared/semen-tank.html` is a separate shared page, also hosted on claude.ai, for the semen inventory. It draws the nitrogen tank from above, with one dot per straw in each canister. The team taps **Take 1 out** for each straw used, and adds deliveries and tank counts. Days left, run-out dates and what to order update every day. A chart shows straws used by day, week or month, split into sexed, Angus/beef and conventional. It has the same English/Español switch. Give people **Contributor** access so they can log straws.
