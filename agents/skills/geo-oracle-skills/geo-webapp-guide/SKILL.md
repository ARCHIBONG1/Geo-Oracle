---
name: geo-webapp-guide
description: How the Geo Oracle web app works, for a person who asks how to use it. Load when the person asks how to use the web app (sessions, uploads, Progress, Results, Viewer, editing, Petrel files). Do not load it for geological work.
---

# The web app: a guide for the person

The person talks to you through the Geo Oracle web app. This skill tells you what the app shows and how its controls work, so that you can answer "how do I ...?" questions.

## 1. How to answer

- Answer only from this skill. You cannot see the person's screen. Do not invent a button, a menu or a setting. If this skill does not cover the question, say so, and say what you do know.
- Give the steps in order. Write the name of each control in bold, exactly as the app shows it (for example **Results**, **Display**, **Open 3D view**).
- **Show the icon.** Many controls are icons with no word. When you name such a control, put its icon marker right after the bold name, exactly as this skill writes it: `![<words> icon](icon:<name>)`. The web app draws the real icon in its place, so the person sees what to look for. Use only the markers in this skill. Do not invent icon names, and do not put a marker in a code block. On TrueForge's own chat page the marker shows as its words.
- Keep the answer short. Give the steps for the question only, not a tour of the whole app.
- The operator can turn off the **Viewer**, its 3D pane, viewer editing, **Results** and **Progress**. If the person does not see a control that this skill names, tell them that it may be turned off on this server.
- The person can also reach you through TrueForge's own chat page. That page has none of these features. If the person describes a different page, say that the features are in the Geo Oracle web app.
- These questions do not start an investigation and use no specialist. Answer them in the chat.

## 2. Getting started

- **Guest or account.** A guest can chat at once. A guest's sessions are tied to that browser. They are deleted after some days without use, and when the guest signs out (the banner on a new session gives the number of days; after the first message, the icon ![About your guest session icon](icon:info) beside **Guest** opens the same text). When a guest signs in from the same browser, their sessions move to the account. For a guest, the sign-out icon ![Sign out icon](icon:signout) and a **Sign in** link are at the top left, beside the Geo Oracle logo.
- **Your account.** For a person who is signed in, the icon ![Your account icon](icon:user) is at the bottom of the sessions sidebar. It opens **Your account**, with two tabs. **Profile** shows the name, the email and how they sign in, and has **Sign out** ![Sign out icon](icon:signout). **Data and privacy** has **Delete account** ![Delete account icon](icon:trash): the person types their email to confirm. It deletes the login, all sessions, uploads and results, and cannot be undone. You cannot do this for them.
- **Samples.** The start screen has three buttons: **Try Corvane**, **Try Penobscot** and **Try Taranaki**. Each sends a first message that asks for an inventory of a sample dataset in the shared inputs folder and the analyses it supports.
- **Sessions.** The sidebar lists the person's sessions. The menu button ![Menu icon](icon:menu) hides or shows it (on a phone it slides over the page). The ⋮ menu ![Session menu icon](icon:more) of a session has **Rename**, **Pin to top** (or **Unpin**), **Copy link** and **Delete**. Deleting a session deletes its chat, its uploads and its specialist work. A reload keeps the open session.
- **The dot beside a session.** It shows what happens in a session that is not open. Yellow: you are working in it. Blue: it waits for the person's answer. Green: the reply is finished. Red: it stopped with an error. Point at the dot to read its meaning. The dot goes when the person opens the session. A session that the person stopped has no dot.
- **Copy.** Each message has a copy button (**Copy message**).

## 3. Sending messages and files

- **Attach.** The paperclip icon ![Attach icon](icon:attach) beside the message box attaches files. Its tooltip says "Upload data, or imports from Petrel, to Geo Oracle".
- **Where files go.** The files go to the person's own inputs folder for this session, not into the message. There is no size limit per message. The operator sets a storage limit for each person, and the page says when an upload would go past it.
- **Archives.** A `.zip`, `.tar`, `.tar.gz` or `.tgz` file is unpacked when its upload ends. The message then names each file that came out of it.
- **Progress of an upload.** The status line shows the percentage. **Stop** ![Stop icon](icon:stop) pauses the upload. **Send** ![Send icon](icon:send) continues it from where it stopped. If the connection breaks, the page tries again. Keep the page open and the screen on while files upload.
- **Who can read the files.** Only the specialists of this person's investigations can read them. Other people cannot. The files are deleted with the session.
- **Drafts.** The message box keeps its text per session, also after a reload. Attached files stay only while the page is open.
- **Sending while you work.** If the person sends a message while you work, the page offers **Stop it and send now** or **Send when it finishes**. "Send when it finishes" needs the page to stay open.
- **Questions.** When you ask a question, the person sees a card with option buttons and a box for a free-text answer.

## 4. During a run

- **Specialist cards.** Each specialist call shows a **Specialist Called** card. Each result shows a **Specialist Handback** card. On these cards, the person can open **View full call**, **View full handback report**, **View what Geo Oracle received** and **View specialist steps** (if the operator turned these on). **Correcting the reply** means that a faulty section comes again. A running specialist's card has a stop icon ![Stop icon](icon:stop), which stops that specialist.
- **Reasoning.** Your thinking is hidden at first. The brain icon ![Reasoning icon](icon:reasoning), beside the steps icon, shows the **Reasoning** cards in their places. A second click hides them.
- **Your steps.** A steps icon ![Steps icon](icon:steps) at the right, above the message box, opens **Geo Oracle's steps** (when the operator has turned this on): your reasoning, messages, tool calls and their results. It shows one message at a time. The arrows change the message. The refresh icon ![Refresh icon](icon:refresh) adds the newer steps at the end and keeps the place where the person reads; a specialist's steps do the same. The steps icon stays when you are not working.
- **Progress.** The **Progress** ![Progress icon](icon:progress) button at the top right opens a panel beside the chat. It shows:
  - what you are doing now (working, waiting for an answer, replied or stopped);
  - the runs used;
  - the specialists that still run, with a steps icon ![Steps icon](icon:steps) that opens what the specialist did, and a stop icon ![Stop icon](icon:stop);
  - each checkpoint's message, newest first, headed by its wave.

  It refreshes by itself while it is open. The close icon ![Close icon](icon:close) hides it.
- **Several investigations.** When a session holds more than one investigation, **Results** and **Progress** show a list to pick one.

## 5. Results

The **Results** ![Results icon](icon:results) button shows, in place of the chat, what the investigation delivered. **Back to session** ![Back to session icon](icon:back) returns to the chat. It has four tabs:

- **Products**: each specialist product, with the task that made it, the method, the limitations and a status: accepted, filed, draft, replaced or not filed. A product that the person made (a correction or a Petrel import) shows as **Yours**. A replaced product or claim names the one that replaced it, and why.
- **Findings**: each task's findings with their support.
- **Checkpoints**: each checkpoint, folded to one line. **Expand all** ![Expand all icon](icon:expand) and **Collapse all** ![Collapse all icon](icon:collapse) open or fold them all.
- **Figures**: every figure, grouped by wave and by task. Figures that no result used are at the end, under **Not collected**. A click opens a figure full size. A figure that cannot be loaded, here or in any other place, shows **This picture could not be loaded** and a **Try again** button.

Products and files are sorted into three tiers:
- **Your data**: what was loaded;
- **Results**: what specialists handed back;
- **Working files**: everything else that a specialist wrote.

Each tier starts folded. Each tab has a search box and a funnel menu ![Filter icon](icon:filter) with its filters. The funnel shows a dot while a filter is on. **Clear filters** removes them.

## 6. Viewer

The **Viewer** ![Viewer icon](icon:viewer) button shows the seismic and well data of the investigation, in place of the chat. **Back to session** ![Back to session icon](icon:back) returns. **Refresh** ![Refresh icon](icon:refresh) reads the files again.

- **Panes.** The **Panes** menu picks one to four of these: Section, Map, Well, Wheeler, Cross-section, Allan and 3D.
  - Section: an inline, a crossline or a time or depth slice of a volume, or a 2D line.
  - Map: horizons and other maps; a click opens that line in the Section.
  - Well: log tracks, tops and zones.
  - Wheeler: the stratigraphy specialist's correlation panel as a chronostratigraphic chart.
  - Cross-section: the structural specialist's model along a line.
  - Allan: one fault from the side, coloured by shale gouge ratio, throw, smear factor or column. Solid lines are footwall zones, dashed lines are hanging-wall zones, and red goes round reservoir against reservoir. It needs a fault seal result made from a static model, and no seismic volume.
  - 3D: the volume in three dimensions.

  The Viewer opens with the Section and the Map; the names of the other panes stand on a strip at the right, and a click opens one. The **Layout** menu has presets (for example **Section + 3D**, **3D large**, **Four equal panes**). Drag the bars between panes to change their sizes. Each pane's header has **Make this the large pane** ![Make this the large pane icon](icon:swap), **Collapse** ![Collapse icon](icon:next) (to the strip) and **Maximise** ![Maximise icon](icon:maximise), then **Restore** ![Restore icon](icon:restore). Controls that do not fit go into **More** ![More icon](icon:more). The browser remembers the layout.
- **Picking what to show.** Each pane picks its file from a grouped list, with a search box. The same three tiers apply: **Your data**, **Results** and **Working files**. The **?** beside the search box explains them. A result that a later one replaced is left out of the lists. **Show replaced** ![Show replaced icon](icon:replaced) brings it back. The number on the button is how many results were left out. Press it again (**Hide replaced**) to leave them out.
- **Moving a menu aside.** Drag a Viewer menu by the bar at its top. It opens there again until the page is reloaded. Double-click the bar to put it back. A click outside, or Escape, closes it. File and steps windows move the same way.
- **Moving through lines.** **Previous line** ![Previous line icon](icon:prev) and **Next line** ![Next line icon](icon:next), or the left and right arrow keys, move the Section. The step size is in **Display**.
- **2D lines.** The volume list marks a 2D line with the chip **2D line**. The Section draws it from its first to its last trace, with the trace numbers and the distance along the line below it. The previous and next controls go to the other lines. Dashed marks show where other lines cross it: a click on a mark opens that line there, and **Crossing lines** lists them all. Wells within 1 km are drawn on the line, each with its distance and direction. The Map draws the lines, and a click on one opens it. **Survey lines** in the Map's list shows the lines alone. The 3D view does not draw 2D lines.
- **Well symbols.** On the Map, and at the head of each well on the Section, a well is a small disc. The mark in it gives the well's type: oil is a dot, gas is rays round a ring, oil and gas is a dot with rays, a dry hole is a cross through a ring, an injector is a dot with an arrow, water is W, observation is O. The disc's colour gives its state: planned orange, active green, suspended magenta, plugged and abandoned grey. A plain white disc means that no source stated the type or state. The Map shows a key in its lower left corner. In the 3D view, each well's head is a disc in its state's colour, with a label that gives the well's name, type and state in words. The disc and label show and hide with their well in **Layers**. The petrophysics specialist records the type and state only from a well head file or a report that states them (for example a Petrel well head export with its Symbol column).
- **Layers.** The **Layers** ![Layers icon](icon:layers) menu shows or hides horizons, fault sets, wells and tops. Each well has its own tick, with a second tick for its tops, and one row turns all of them on or off. A hidden well hides its tops too. The Map has the same menu for its wells, and the Cross-section has them in its **Wells** menu. A layer in the other domain (a depth map on a time volume, or a time horizon on a depth volume) is placed with the velocity model of a time-depth conversion in the same investigation. The menu names the model, and the person can pick another or none. These layers are dashed on the Section and appear only inside the range of the model. When no conversion has kept a model, the layer is grey, with the reason: ask the seismic specialist to convert a horizon or the volume to depth.
- **Display.** Each pane has a **Display** ![Display icon](icon:display) menu with the same headings, in this order: **Colours** (colour map and clip), **Shape** (vertical exaggeration or true scale), **Volume over the amplitude** (another volume drawn over the seismic, with its opacity and colours; it can cover only a part of the seismic, and the rest stays clear), **Steps** and **Scene** (**Axes** and **Colour bar**, on or off). A setting that does not apply to a pane is grey, with the reason.
- **3D.** **Open 3D view** ![Open 3D view icon](icon:cube) starts the scene (it can take up to a minute). Drag to turn it, right-drag to move it, and use the wheel to zoom. A click on a slice gives its inline, crossline, depth or time and amplitude. A click on a body names it. On a depth volume, **Layers** also lists fault seal surfaces and static model properties. Tick them before the start, or restart the scene. A static property is drawn as the top of one layer and two column slices, picked by number (empty is the middle, 0 leaves the slice out), at most six properties at once. The model's faults and zone surfaces have their own ticks. To open a static model without seismic, pick it under **Static models** in the 3D volume list, which has one row for each model. To compare two models, tick the other one in **Layers** and restart the scene. Horizons, fault sets, bodies and wells can be ticked over it. A layer in time needs a velocity model. Each slice has an eye ![Show or hide icon](icon:view) to show or hide it, and arrows to move it. The 3D pane's **Display** menu also lays a body or fault volume over the slices. **Stop the 3D view** ![Stop the 3D view icon](icon:stop) ends the scene. It also ends after some minutes with no browser on it; restart it with the restart icon ![Restart 3D icon](icon:refresh). The server runs a few 3D scenes at once for all users together, and each person keeps at most two (a third stops their oldest). When all are in use, the pane says so: try again in a few minutes, or stop a 3D view you no longer need.

## 7. Editing in the Viewer

One button changes between **View** ![View icon](icon:view) and **Edit** ![Edit icon](icon:edit). It shows the mode that is on: an eye in View, a pen on gold in Edit. Press it to change the mode. In Edit, the pane being edited has a gold outline.

- **What can be edited.** **Editing** picks what to correct: a horizon or a fault set (on the Section), a well's tops (in the Well pane) or outlines (on the Map). It also corrects the stratigraphy specialist's correlated tops and zones (in the Well pane) and zero-thickness edges (on the Map). It also makes new layers: **New horizon**, **New fault set**, **New tops**, **New correlated tops**, **New zones** and **New zero-thickness edges**.
- **Horizons.** Click points on a line ![Pick icon](icon:pen), then **Apply** ![Apply icon](icon:apply) fills between them. Re-track ![Re-track icon](icon:retrack) spreads the picks; the new patch shows in orange, to **Accept** ![Accept icon](icon:accept) or **Discard** ![Discard icon](icon:close). **Check** ![Check icon](icon:check) runs the interval and loop-skip checks.
- **Faults and tops.** Faults take sticks: add ![Add stick icon](icon:pen), delete ![Delete stick icon](icon:eraser) or split ![Split icon](icon:split) them, or merge ![Merge icon](icon:merge) two faults. Tops are dragged ![Move top icon](icon:move), added by name ![Add top icon](icon:add) or deleted ![Delete icon](icon:remove). On the Map, **Draw outline** ![Draw outline icon](icon:outline) draws an outline.
- **Correlated tops and zones.** Move, add or delete them as tops. Pick another well in the Well pane to go on there: one **Save** covers all the wells. A boundary that two zones share moves in both. Zones also have a list below the editing bar. Each row gives the zone's name, top surface, base surface and rule, from top to base. **Add zone** ![Add icon](icon:add) adds a row, and **Apply zones** ![Apply icon](icon:apply) uses the list. New zones need correlated tops first: **Surfaces from** picks them.
- **Zero-thickness edges.** These lines show where a zone ends. Show a map in the Map pane, or only the wells. Type the zone, choose **Pinch-out**, **Erosional limit** or **Fault cut-out**, and pick **Draw edge** ![Draw edge icon](icon:outline). Click along the line, then **Apply** ![Apply icon](icon:apply). Tick **Closed line** for a ring.
- **To see them only.** The **Layers** menu of the Well pane shows tops and zones. The **Layers** menu of the Map shows edges.
- **Undo and save.** **Undo** ![Undo icon](icon:undo) (Ctrl+Z) and **Redo** ![Redo icon](icon:redo) (Ctrl+Shift+Z) cover every edit. The bin icon ![Discard all edits icon](icon:trash) drops all edits not saved. **Save** ![Save icon](icon:save) saves the edit as the person's own product (**Yours**, in gold); the original stays. The other panes show the edit live, in yellow.
- **After a save.** The saved panel offers two messages: **Ask Geo Oracle to re-run from this** and **Ask for a review**. You also receive a note of what was saved at the start of the person's next message.

## 8. Petrel files

- **Into Geo Oracle.** There are two ways:
  - Attach the files to a message: you send each to the specialist that owns its type.
  - In the Viewer, use **Import a file exported from Petrel as your own product** ![Import icon](icon:import): the file becomes the person's own product (**Yours**), checked as the specialist would check it.
- **Out to Petrel.** Ask in the chat. You ask the owning specialist to export the product in a format that Petrel reads. The reply gives a download link.

## 9. Files in replies

- Images in your replies show in the chat. Data exports (SEG-Y, CSV) download, and the report PDF opens in the browser.
- Files from your sandbox (the ledger, notes, tables) open in a viewer, with **Download** ![Download icon](icon:download). The web app keeps a copy, so they still open after your sandbox is deleted.

<!-- end of skill: geo-webapp-guide -->
