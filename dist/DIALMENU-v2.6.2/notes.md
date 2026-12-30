
New
- Setup asks whether you want to edit the menus while the BBS runs, and sets it
  up for you. After an update from inside DIALMENU, which shows no Setup pages,
  DIALMENU asks once itself.
- The setup is confirmed in two steps. DIALMENU says when the module is in the
  BBS folder and that one restart of the BBS is left. After the restart it reads
  the menus through the module and says that the setup is complete. If the BBS is
  back and the module doesn't answer, it says so, and where to look.

Fixed
- With the BBS up and live editing not set up yet, DIALMENU said "The menu tree
  is open in another program" and opened nothing, so live editing could not be
  turned on either. A running BBS keeps its menu file to itself. DIALMENU now
  explains that and offers to set live editing up right there. Leave the window
  open while you restart the BBS, and the menus open by themselves.
- The full check could not read the menu tree while the BBS was up. It now gets
  the pages from the BBS, once live editing is on. The C/S menus are checked
  only with the BBS shut down.
- File, Open BBS folder could refuse the menu file of a BBS that was running.

