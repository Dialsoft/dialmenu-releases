
Fixed
- A menu with a theme left out every option that is hidden without its key, also
  for callers who have the key. The SYSOP menu of a BBS, where every option needs
  the key SYSOP, came up as "There is nothing on this menu yet", and the way to
  it was missing from TOP.
- When everybody who can reach a menu holds the key, its options are now simply
  drawn. That is the case for most SYSOP menus. DIALMENU draws your screens again
  by itself the first time you open the BBS.

New
- Options for key holders: an option that is hidden without its key now appears
  on a themed menu for the callers who have the key, and for nobody else. This
  works for ANSI, plain text and RIP callers. DIALMENU offers to turn it on when
  your menus need it, and it is in the Tools menu.
- For that DIALMENU puts a small module in the BBS folder, DIALSHOW. It has no
  settings and no menu page, and it only reads the lists that DIALMENU writes in
  DIALTHEM. You can put it in while the BBS is up. It works after one restart.
- DIALMENU says which options are not on a screen: under the live preview, and
  beside the name of the screen file.

Changed
- Menu theme, Locked: "Leave out hidden ones" is now "Only for key holders".
  Without DIALSHOW it does what it did before.

Good to know
- An option with a percent sign in its text can't be shown this way, because the
  BBS gives that sign a meaning of its own. DIALMENU names such an option.
- Until the BBS has restarted with DIALSHOW, nobody sees these options, and
  callers without ANSI see a gap in the right edge of the frame.
- The letter of an option always worked, on the screen or not.

