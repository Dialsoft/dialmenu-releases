
New
- Above the options of a menu there are now 25 cells, one for each space the
  BBS has on a menu, with the count beside them, such as "14 of 25 spaces used,
  11 free". They turn amber when three or fewer are free, and red when the
  menu is full.
- Hold the mouse over that line for the letters that are still free, a warning
  when the BBS's own display of the menu is longer than a caller's screen, and
  how to make room.
- In the tree a menu that is full says Full, and one that is almost full says
  how many spaces are free.
- Every list of menus to choose from shows the free spaces of each menu: Add
  page, Move, Also show, and the wizard. Full menus are in the list too, marked
  as full, where Add page used to leave them out without a word.
- A new option says how many spaces are left after it, and the tooltip of its
  letter lists the letters that are free.

Fixed
- Sending an option you already have to a page that doesn't exist yet, and
  making that page on the spot: DIALMENU said the option's own letter was in
  use, or on a full menu forgot the menu. The option now keeps its place.

Good to know
- 25 options on a menu is a limit of the BBS itself (MAXSEL in its SDK). A menu
  below it takes one space and has 25 of its own, and the wizard can move
  options to a new menu for you.

