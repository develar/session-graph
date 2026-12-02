# Session Graph

A page app for the IDE that shows every agent session of every project on one time graph, so you can see at once
which session waits for you, what the others do, and what finished.

![Session Graph with invented sessions](docs/screenshot.png)

The image shows invented sessions.

## What it shows

- **The answer first.** One line tells whose move it is: "2 sessions wait for you", or "Nothing waits for you".
- **Your move.** A card for each session that waits for you, with the question of its agent and how long it has
  waited, the longest wait first. A session that stopped with an error gets a card too. The keys `1` to `9` open the
  cards. A line under the cards lists the finished sessions that you have not read.
- **The graph.** Each session is a row with its title, and a mark on a time axis that runs to "now". The axis is
  logarithmic: the last hour takes as much room as the days before it. The bar of a working session runs to "now",
  and the bar of a session that waits for you grows while it waits.
- **The links.** A dashed line is a fork, where it left its parent. An arrow is a chain, and a step that still waits
  for its predecessor is a hollow circle on the "now" line. Point to a row to see its links.
- **The structure and the history.** The live sessions are grouped by project and by session group. The finished
  ones follow as a log: today, yesterday, the last 7 days, older.

Click a row, or press Enter on it, to open the session. The arrow keys move between the rows. A finished session has
the button Archive.

## Install

The app needs an IDE with Air that runs apps of the user from `~/.air/apps` (`air-ide help user-apps` describes
them).

1. Copy `session-graph.yaml` to `~/.air/apps/session-graph.yaml`.
2. Copy `session-graph/graph.html` to `~/.air/apps/session-graph/graph.html`.
3. Open the tool window Session Graph in the IDE, and approve the app in its banner. The IDE asks again after each
   change of the page.

The app file declares three views of the same page: a tool window, an editor tab and a window. The two buttons in the
title of the tool window open the other two.

## What the page reads

The page is one HTML file with no dependency and no network access. It reads the live data of the IDE, `air.host`,
and draws itself again at each change.

Some marks need facts that an older IDE build does not give. Without them the page still works, with less on the
graph:

| Fact of a session | Without it |
| --- | --- |
| `createdAt`, the start of the session | no thin line of the life of the session |
| `promptedAt`, the last prompt | the bar of a working session starts at its last change, not at its prompt |
| `cost` | no cost at the end of a row |
| `issues` | no issue links beside a title |

## Status

A working prototype. The pointer, the keyboard, Open and Archive have not been tested by hand in every view.
