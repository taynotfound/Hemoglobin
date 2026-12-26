# The changes for Platelet

This is a modified version of [Hemoglobin](https://github.com/G-man3207/Hemoglobin) by Gustaf Ekfeldt, not the original,
and its author has no part in the changes. They were made from 26 December 2026 on by
[taynotfound](https://github.com/taynotfound), for the browser [Platelet](https://github.com/taynotfound/platelet), which runs
this program as its engine for ordinary pages. All of it is under the GNU General Public License, version 3, like the original.

- `embed.blood`: `hemo --embed FOLDER` draws pages for another program. It opens no window of its own, takes commands over
  the socket `FOLDER/s`, and puts its pictures into the file `FOLDER/frames`.
- `guests.blood`: what those pages get besides: a dark look, login keys in fields, choosing files.
- `blocking.blood`: requests to hosts of advertisers and trackers stay here.
- Small changes for these in `browser.blood`, `hear.blood`, `main.blood`, `profile.blood`, `past.blood`, `zooming.blood`,
  `agent/commands.blood`, `plugin/plugins.blood` and others: `git log` has them all.

Please report mistakes of this version to Platelet, not to the author of Hemoglobin.
