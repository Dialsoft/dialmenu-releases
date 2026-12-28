
New
- Tools, Whole menu when callers come back: turns the BBS's own setting SHORTM
  on (LONG) or off (SHORT), so you don't need the configuration editor. Off, as
  the BBS comes, a caller who comes back from a menu below or from a module gets
  only the short prompt. On, they see the whole menu every time.
- It counts for every menu of the BBS, with or without a theme. A check mark in
  the Tools menu shows that it is on.
- Shut the BBS down first; it works from the next start. DIALMENU changes one
  word in WGSMAJOR.MSG, and keeps a copy of the file in DIALMENU\REVISIONS.

Fixed
- The world map switch and this one wait until the BBS's configuration editor is
  closed. It writes WGSMAJOR.MSG when it closes, so a change made while it was
  open could get lost.

