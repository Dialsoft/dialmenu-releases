
New
- DIALEDIT.EXE edits the menu tree in a normal Windows window while the BBS
  is shut down, in place of the text-mode editor that comes with the BBS.
  - The whole tree on the left, the selected page on the right. Change any
    field right there: name, type, title, module, command, file, screen,
    /GO, keys.
  - Drag a page to another menu to move it, or hold Ctrl to show it on both.
  - Add page makes the page and its menu option in one window, and suggests
    a name, a text and a free letter.
  - Renaming or deleting a page brings every menu option along.
  - Undo and redo, up to 200 changes. Search, and tooltips on everything.
  - Problems are listed as you work; double-click one to go to it.
- Saving is careful: it refuses while the BBS runs, writes only the pages you
  changed through the BBS's own database engine, reads everything back, and
  restores the old file if anything is off.
- Revisions: DIALEDIT keeps WGSMENU2.DAT as a numbered copy in
  DIALMENU\REVISIONS when you open it, before any editing, and before each
  save. File, Revisions lists them and brings any of them back.
- A manual for DIALEDIT (PDF, F1 in the program).

Good to know
- Not yet run on a live BBS. The save was tested on the stock menu tree with
  a stand-in for the Btrieve engine. Keep your own copy of WGSMENU2.DAT
  before the first save.
- The old Windows client tree in the same file is left exactly as it is.
- The checker, DIALMENU.EXE, works as before and is still read-only.

Testing
- About 44,000 checks on the data, load and save code, including every way
  the engine can fail during a save (the file must come back byte for byte),
  3,000 random edits and 400 damaged files, with memory error checking on.
- DIALEDIT.EXE operated by keyboard under Wine: add a page, save, compare
  the revisions, check the result with DIALMENU, and refuse while the BBS runs.

