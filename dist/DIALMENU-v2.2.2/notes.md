
Fixed
- The menus came out with # % : and = instead of blocks and lines for callers
  whose account does not have the system type IBM PC. The BBS goes by the
  account, not by the terminal, and gives them the .ANS file, which had plain
  characters. Now .ANS has the same picture as .IBM, large letters included.
- The top of the frame disappeared on menus with DialSoft Marquee (DIALMARQ),
  which scrolls its text on line 1. Menus with a theme now start on line 2.

New
- Blocks, in the Menu theme window: the picture with blocks for all ANSI callers
  (standard), or only for PC callers, for a BBS whose callers can't show them.
- When DIALMENU opens a BBS whose menus were drawn by 2.2.1, it draws them again
  by itself. Screens you touched up yourself stay as they are.

Good to know
- The BBS has a setting for what callers see when they come back to a menu:
  SHORTM in Configuration Options, level 4, "When exiting to a menu, use short
  form or long?". SHORT, the standard, shows only the short prompt. LONG shows
  the whole screen, on every menu of the BBS.

