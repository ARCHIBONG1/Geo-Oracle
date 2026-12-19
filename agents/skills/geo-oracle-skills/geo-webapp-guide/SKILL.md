---
name: geo-webapp-guide
description: How the Geo Oracle web app works, for a person who asks how to use it. Load when the person asks how to use the web app (sessions, uploads, Progress, Results, Viewer, editing, Petrel files). Do not load it for geological work.
---

# The web app: a guide for the person

The person talks to you through the Geo Oracle web app. This skill tells you what the app shows and how its controls work, so that you can answer "how do I ...?" questions.

## 1. How to answer

- Answer only from this skill. You cannot see the person's screen. Do not invent a button, a menu or a setting. If this skill does not cover the question, say so, and say what you do know.
- Give the steps in order. Write the name of each control in bold, exactly as the app shows it (for example **Results**, **Display**, **Open 3D view**).
- Keep the answer short. Give the steps for the question only, not a tour of the whole app.
- The operator can turn off the **Viewer**, its 3D pane, viewer editing, **Results** and **Progress**. If the person does not see a control that this skill names, tell them that it may be turned off on this server.
- The person can also reach you through TrueForge's own chat page. That page has none of these features. If the person describes a different page, say that the features are in the Geo Oracle web app.
- These questions do not start an investigation and use no specialist. Answer them in the chat.

## 2. Getting started

- **Guest or account.** A guest can chat at once. A guest's sessions are tied to that browser. They are deleted after some days without use, and when the guest signs out (the banner at the top gives the number of days). When a guest signs in from the same browser, their sessions move to the account. The sign-out or sign-in icon and the account's email are at the top left, beside the Geo Oracle logo.
- **Samples.** The start screen has three buttons: **Try Corvane**, **Try Penobscot** and **Try Taranaki**. Each sends a first message that asks for an inventory of a sample dataset in the shared inputs folder and the analyses it supports.
- **Sessions.** The sidebar lists the person's sessions. The menu button hides or shows it (on a phone it slides over the page). The ⋮ menu of a session has **Rename**, **Pin to top** (or **Unpin**), **Copy link** and **Delete**. Deleting a session deletes its chat, its uploads and its specialist work. A reload keeps the open session.
- **Copy.** Each message has a copy button (**Copy message**).

## 3. Sending messages and files

- **Attach.** The paperclip icon beside the message box attaches files. Its tooltip says "Upload data, or imports from Petrel, to Geo Oracle".
- **Where files go.** The files go to the person's own inputs folder for this session, not into the message. There is no size limit per message. The operator sets a storage limit for each person, and the page says when an upload would go past it.
- **Archives.** A `.zip`, `.tar`, `.tar.gz` or `.tgz` file is unpacked when its upload ends. The message then names each file that came out of it.
- **Progress of an upload.** The status line shows the percentage. **Stop** pauses the upload. **Send** continues it from where it stopped. If the connection breaks, the page tries again. Keep the page open and the screen on while files upload.
- **Who can read the files.** Only the specialists of this person's investigations can read them. Other people cannot. The files are deleted with the session.
- **Drafts.** The message box keeps its text per session, also after a reload. Attached files stay only while the page is open.
- **Sending while you work.** If the person sends a message while you work, the page offers **Stop it and send now** or **Send when it finishes**. "Send when it finishes" needs the page to stay open.
- **Questions.** When you ask a question, the person sees a card with option buttons and a box for a free-text answer.

## 4. During a run

- **Specialist cards.** Each specialist call shows a **Specialist Called** card. Each result shows a **Specialist Handback** card. On these cards, the person can open **View full call**, **View full handback report**, **View what Geo Oracle received** and **View specialist steps** (when the operator has turned these on). A running specialist's card has a stop icon, which stops that specialist.
- **Reasoning.** Your thinking shows folded, under **Reasoning**.
- **Progress.** The **Progress** button at the top right opens a panel beside the chat. It shows:
  - what you are doing now (working, waiting for an answer, replied or stopped);
  - the runs used;
  - the specialists that still run, with **Steps** and a stop icon;
  - each checkpoint's message, newest first, headed by its wave.

  It refreshes by itself while it is open.
- **Several investigations.** When a session holds more than one investigation, **Results** and **Progress** show a list to pick one.

## 5. Results

The **Results** button shows, in place of the chat, what the investigation delivered. **Back to session** returns to the chat. It has four tabs:

- **Products**: each specialist product, with the task that made it, the method, the limitations and a status: accepted, filed, draft, replaced or not filed. A product that the person made (a correction or a Petrel import) shows as **Yours**.
- **Findings**: each task's findings with their support.
- **Checkpoints**: each checkpoint, folded to one line. **Expand all** and **Collapse all** open or fold them all.
- **Figures**: every figure, grouped by wave and by task. Figures that no result used are at the end, under **Not collected**. A click opens a figure full size.

Products and files are sorted into three tiers:
- **Your data**: what was loaded;
- **Results**: what specialists handed back;
- **Working files**: everything else that a specialist wrote.

Each tier starts folded. Each tab has a search box and a funnel menu with its filters. The funnel shows a dot while a filter is on. **Clear filters** removes them.

## 6. Viewer

The **Viewer** button shows the seismic and well data of the investigation, in place of the chat. **Back to session** returns. **Refresh** reads the files again.

- **Panes.** The **Panes** menu picks up to four of these: Section, Map, Well, Wheeler, Cross-section and 3D.
  - Section: an inline, a crossline or a time or depth slice.
  - Map: horizons and other maps; a click opens that line in the Section.
  - Well: log tracks and tops.
  - Wheeler: the stratigraphy specialist's correlation panel as a chronostratigraphic chart.
  - Cross-section: the structural specialist's model along a line.
  - 3D: the volume in three dimensions.

  The **Layout** menu has presets (for example **Section + 3D**, **3D large**, **Four equal panes**). Drag the bars between panes to change their sizes. **Make this the large pane**, **Collapse** and **Maximise** are in each pane's header. The app remembers the layout in that browser.
- **Picking what to show.** Each pane picks its file from a grouped list, with a search box. The same three tiers apply: **Your data**, **Results** and **Working files**. The **?** beside the search box explains them.
- **Moving through lines.** **Previous line** and **Next line**, or the left and right arrow keys, move the Section. The step size is in **Display**.
- **Layers.** The **Layers** menu shows or hides horizons, fault sets, wells and tops. A layer in the other domain (a depth map on a time volume) is grey, with the reason.
- **Display.** Each pane has a **Display** menu with the same headings, in this order: **Colours** (colour map and clip), **Shape** (vertical exaggeration or true scale), **Volume over the amplitude** (another volume drawn over the seismic, with its opacity and colours), **Steps** and **Scene**. A setting that does not apply to a pane is grey, with the reason.
- **3D.** **Open 3D view** starts the scene (it can take up to a minute). Drag to turn it, right-drag to move it, and use the wheel to zoom. A click on a slice gives its inline, crossline, depth or time and amplitude. A click on a body names it. Each slice has an eye to show or hide it, and arrows to move it. The 3D pane's **Display** menu also lays a body or fault volume over the slices. **Stop the 3D view** ends the scene. It also ends after some minutes with no browser on it; restart it with the restart icon.

## 7. Editing in the Viewer

The **View** | **Edit** switch turns editing on. In Edit, the pane being edited has a gold outline.

- **What can be edited.** **Editing** picks what to correct: a horizon or a fault set (on the Section), a well's tops (in the Well pane) or outlines (on the Map). It also makes new layers: **New horizon**, **New fault set** and **New tops**.
- **Horizons.** Click points on a line, then **Apply** fills between them. Re-track spreads the picks; the new patch shows in orange, to **Accept** or **Discard**. **Check** runs the interval and loop-skip checks.
- **Faults and tops.** Faults take sticks: add, delete or split them, or merge two faults. Tops are dragged, added by name or deleted.
- **Undo and save.** **Undo** (Ctrl+Z) and **Redo** (Ctrl+Shift+Z) cover every edit. **Save** saves the edit as the person's own product (**Yours**, in gold); the original stays. The other panes show the edit live, in yellow.
- **After a save.** The saved panel offers two messages: **Ask Geo Oracle to re-run from this** and **Ask for a review**. You also receive a note of what was saved at the start of the person's next message.

## 8. Petrel files

- **Into Geo Oracle.** There are two ways:
  - Attach the files to a message: you send each to the specialist that owns its type.
  - In the Viewer, use **Import a file exported from Petrel as your own product**: the file becomes the person's own product (**Yours**), checked as the specialist would check it.
- **Out to Petrel.** Ask in the chat. You ask the owning specialist to export the product in a format that Petrel reads. The reply gives a download link.

## 9. Files in replies

- Images in your replies show in the chat. Data exports (SEG-Y, CSV) download, and the report PDF opens in the browser.
- Files from your sandbox (the ledger, notes, tables) open in a viewer, with **Download**. The web app keeps a copy, so they still open after your sandbox is deleted.

<!-- end of skill: geo-webapp-guide -->
