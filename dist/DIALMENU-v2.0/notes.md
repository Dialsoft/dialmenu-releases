
New
- DIALMENU now edits the menu tree in a normal Windows window while the BBS
  is shut down, in place of the text-mode editor that comes with the BBS.
  - The whole tree on the left, the selected page beside it. Change any
    field right there: name, type, title, module, command, file, screen,
    /GO, keys.
  - A list of every installed module, with the menus each one is on. Drag a
    module to the exact place on a menu where callers should see it.
  - Drag pages and options the same way, to another menu or to another place
    on the same one. Hold Ctrl to show a page on both menus.
  - Add page makes the page and its menu option in one window, and suggests
    a name, a text and a free letter.
  - Renaming or deleting a page brings every menu option along.
  - A clean, modern look: cards, icons, clear colors, sharp on high-DPI
    screens.
  - Undo and redo, up to 200 changes. Search, and tooltips on everything.
  - Problems are listed as you work; double-click one to go to it.
- A live preview beside the page shows what callers will see, updated with
  every letter you type and while you drag. Changed lines light up. Click an
  option in it to walk through the BBS as a caller does, or turn on No keys
  to see what a caller without keys gets. Your own ANSI screens and text
  files are shown too. A menu with the BBS's own display is a close likeness;
  the preview says so.
- Turn modules on or off (Ctrl+T), in place of the BBS's own WGSDMOD. Every
  module has a switch. DIALMENU warns first when a menu or another module
  still needs the module, turns on what a module needs along with it, and
  switches nothing while the BBS runs.
- A guided tour explains what a menu tree is and what each part of the window
  does. It opens by itself the first time; Help, Take the tour shows it again.
- A step-by-step wizard for people who don't edit menu trees every day. It
  puts a module on a menu, makes a menu, shows a file, moves, changes or
  removes an option, and explains and repairs problems. It shows the menu as
  callers will see it before anything changes, and one Undo takes back a
  whole job.
- Saving is careful: it refuses while the BBS runs, writes only the pages you
  changed through the BBS's own database engine, reads everything back, and
  restores the old file if anything is off.
- When another program has the menu tree open, DIALMENU names it. If it is a
  program from the BBS folder, one click closes it and carries on with the
  save. Tools, What is using the menu tree? shows the same at any time.
- DIALMENU takes the BBS's database engine (W32MKDE.EXE) with it: an engine
  that nothing uses is closed without asking after a save, when it keeps the
  menu tree from being opened, and when you close DIALMENU. Left behind, it
  can stop the next BBS start with BTRIEVE OPEN ERROR 20. Nothing is closed
  while a BBS is running on the PC or another program is using the engine.
- Fewer clicks: a good save shows in the bar at the bottom instead of in a
  message, and closing with unsaved changes asks one question.
- DIALMENU keeps itself up to date: it looks for a new version when it starts,
  asks you, then downloads it, checks that it is the file Dialsoft published,
  installs it and opens again. Help, Check for updates looks right away; the
  check at the start can be turned off there.
- Revisions: DIALMENU keeps WGSMENU2.DAT as a numbered copy in
  DIALMENU\REVISIONS when you open it, before any editing, and before each
  save. File, Revisions lists them and brings any of them back.
- The installer puts DIALMENU on the desktop and makes a Dialsoft group in the
  Start menu, with DIALMENU, its manual and the uninstaller. Uninstalling
  takes them away again.
- A new manual (PDF, F1 in the program).

Changed
- Editor and checker are one program, DIALMENU.EXE. Double-clicking it opens
  the editor; the check is the Full check button (F9). The separate
  DIALEDIT.EXE from early copies of v2.0 is retired, and the installer
  removes it. Its revisions, log and settings are kept.
- For nightly events: DIALMENU /NOOPEN works as before. To check another
  folder from the command line, add /REPORT: DIALMENU /REPORT C:\BBSV10.

Good to know
- Not yet run on a live BBS. The save was tested on the stock menu tree with
  a stand-in for the Btrieve engine. Keep your own copy of WGSMENU2.DAT
  before the first save.
- The old Windows client tree in the same file is left exactly as it is.
- The full check makes the same 34 checks as v1.0 and only reads.

Testing
- About 51,000 checks on the data, load and save code, including every way
  the engine can fail during a save (the file must come back byte for byte),
  3,000 random edits and 400 damaged files, with memory error checking on.
- The window operated by mouse and keyboard under Wine: drag a module to a
  place on the main menu, check the order, add a page, save, compare
  the revisions, run the full check on the result, and be refused while the
  BBS runs. A program holding the file is named, closed and the save carries
  on. Windows' own list of which programs have a file open was played by a
  stand-in.
- 100 and more checks on what DIALMENU may close, with real processes, and
  that it closes everything it opens: after every way a save, a restore or a
  load can end, no file, database engine or handle stays open.
- A full update from a test server, and a refused update when the download is
  not the published file.
- The save with the real database engine, closing it, and the update have not
  been tried on real Windows yet; the tests run under Wine.

