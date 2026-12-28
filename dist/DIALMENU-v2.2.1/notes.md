
New
- Menu theme (Ctrl+H, or the button in the toolbar): pick a theme, and DIALMENU
  draws the screens of TOP and of every menu below it, with the options each
  menu really has. It makes all four files the BBS can use: .IBM (colors and
  line characters), .ANS (colors), .ASC (no colors) and .RIP (buttons for the
  mouse). The BBS gives each caller the one that suits their terminal.
- Twelve themes: Night sky, City lights, Sunset, Ocean, Phosphor, Amber,
  Inferno, Glacier, Mainboard, Royal, Steel and Quiet. You see your own menus
  in each of them before anything changes, for every kind of terminal.
- Change what you like about a theme: the frame, the title, the picture, the
  letters, the columns, all twelve colors, and a line for the name of your BBS.
- The screens stay right by themselves. When you add, move, rename or remove an
  option, Save draws that menu again. A new menu gets the look from the start.
- It works like CSS on a website. The look is in one file,
  DIALTHEM\DIALTHEM.CSS, which you can also edit in Notepad. One menu can have
  rules of its own: choose Only and its name, or write a block for it.
- The live preview shows a menu in its theme while you edit it.

Safe
- All of it is in a folder of its own, DIALTHEM. Your own TOP.ANS and other
  screens are never changed. "Take it off" gives every menu back what it had.
- If you touch up one of the drawn files yourself, it stays that way until that
  menu or the theme changes, and then a copy goes to DIALMENU\REVISIONS.

Good to know
- When only the theme changed, Save may be used while the BBS is running;
  callers see the new screens the next time they open a menu.
- The BBS shows a screen file when a caller enters a menu, presses Enter alone
  or types ?. Coming back with X from a menu below, it shows only its own short
  prompt; Enter brings the screen. That is how the BBS treats every menu screen,
  also your own. Callers with a RIP terminal get the whole screen every time.
- A screen file is the same for every caller. Options that are hidden without
  their key are left out of it, unless you choose to show them to everybody.

