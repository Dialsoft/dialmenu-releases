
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
  - Undo and redo, up to 200 changes. Search, and tooltips on everything.
  - Problems are listed as you work; double-click one to go to it.
- Saving is careful: it refuses while the BBS runs, writes only the pages you
  changed through the BBS's own database engine, reads everything back, and
  restores the old file if anything is off.
- When another program has the menu tree open, DIALMENU names it, shows where
  it is, says what to do, and offers Retry. Tools, What is using the menu
  tree? shows the same at any time.
- Revisions: DIALMENU keeps WGSMENU2.DAT as a numbered copy in
  DIALMENU\REVISIONS when you open it, before any editing, and before each
  save. File, Revisions lists them and brings any of them back.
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
  BBS runs and while another program has the file. Windows' own list of
  which programs have a file open was played by a stand-in.

