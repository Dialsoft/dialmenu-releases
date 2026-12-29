
New
- Logon on the toolbar (Ctrl+G, or Tools, Logon screen): the first screen that
  callers see. Write the name of your BBS in large letters, up to six lines, the
  question for the User-ID, and what a caller gets whose User-ID isn't known.
  The window shows the screen as you type, with and without ANSI.
- It follows your menu theme, also when you change that later. Or give the logon
  screen one of the twelve themes of its own.
- The picture moves: waves roll, stars twinkle, flames flicker. It stops at the
  first key a caller types, and never gets in the way of the typing. A small
  module does this, DIALLOGN.DLL. DIALMENU puts it in the BBS folder and takes
  it away again; it has no settings and needs no menu page.
- {time} and {date} in a line are filled in for every caller.
- Bring the original back gives the BBS its old logon texts, letter for letter.
- Shut the BBS down the first time, because texts in WGSMAJOR.MSG change. After
  that, other words and other themes count from the next caller on, also while
  the BBS runs. A copy of WGSMAJOR.MSG goes in DIALMENU\REVISIONS first.
- Callers without ANSI get the same words without the picture. Callers with a
  RIP terminal keep the RIP screens of the BBS, with the world map if you put
  it on.
- With DialSoft Marquee: a marquee on the logon screen (*LOGON) waits while the
  picture moves, because only one of them can run there. Turn off The picture
  moves if you'd rather have the marquee. Marquees on the menus run as before.

