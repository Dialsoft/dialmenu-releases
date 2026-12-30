# DIALMENU release notes

> Menu tree editor and checker: edits the menu tree, also while the BBS runs, and finds broken links, missing modules and files, and dead ends in the BBS menu tree
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Versions are X.Y.Z: Z is the revision, one higher for every build
that is handed out. These notes are shipped inside the package as DIALMENU.RLN.

## v2.7.1 (2026-12-30) Take a module offline, and bring it back

New
- Take offline: DIALMENU moves a module out of the BBS folder into an archive,
  with its settings and data. Press On or off above the list of modules (Ctrl+T),
  pick the module and press Take offline. You see every file and why it goes or
  stays before anything moves, and you can take a file off the list.
- Restore puts the module back as it was, file for file, and turned on or off as
  it was. Archived modules are at the end of the same window.
- Nothing leaves the BBS folder until the copy in the archive has been read back
  and compared with every file. If any step fails, everything stays where it was.
- Out of service: while the BBS runs, one button takes a module away from callers
  without a restart. Save sends it to the BBS, and callers read that it is
  temporarily unavailable. The same button puts it back. This needs live editing.

Changed
- Modules that can't be removed can't be removed. Core modules, and any module
  that another active module needs, have a lock and the mark Core or Needed.
  DIALMENU neither turns them off nor takes them offline, and says what needs
  them. Until now it only warned about the second kind.
- The full check and the list of problems know which modules are in the archive.

Good to know
- Shut the BBS down to take a module offline or restore it.
- The archive is an ordinary .ZIP file in DIALMENU\ARCHIVE, and it has a note in
  it on how to restore the module by hand. Uninstalling DIALMENU leaves it there.
- A file that another module names or loads stays in the BBS folder. So do files
  that a module keeps in a folder with another name.
- The module's menu pages stay in the tree, so a restore puts everything back.
  Until then callers can't use them. Remove the options if it stays away longer.
- Changes to user accounts made in the meantime don't reach the archived data.

## v2.6.3 (2026-12-30) Themed menus show the sysop's options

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

## v2.6.2 (2026-12-29) Set up live editing while the BBS is up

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

## v2.6.1 (2026-12-29) Change the menus while the BBS runs

New
- DIALMENU can now change the menus of a BBS that is running. Add, change, move
  and delete pages as always, and press Save. Callers stay online and get the
  new menu the next time the BBS shows it.
- Turn it on once: Tools, Edit while the BBS runs. DIALMENU puts a small module
  in the BBS folder, DIALLIVE, and it works from the next start of the BBS.
- The BBS itself saves the pages. The module checks the whole save first, reads
  every page back afterwards, and undoes everything if one page isn't right.
- The line between the two is private to the PC. Nothing listens on the network,
  Windows lets in only administrators and the account the BBS runs under, and
  the module and DIALMENU each check that the other is the program in your BBS
  folder. DIALMENU sends menu pages only. It never touches the memory of the BBS
  and puts no code into it.
- File, Revisions can bring back an earlier tree while the BBS runs, too.

Good to know
- A module that wasn't loaded when the BBS started still needs a restart, and so
  does turning a module on or off.
- Without DIALLIVE everything is as before: you save with the BBS shut down.

## v2.5.2 (2026-12-29) No more database engine popups

Fixed
- Boxes titled "Microkernel Database Engine" that ask "Client(s) active -
  Shutdown anyway ?" piled up while you worked in DIALMENU. DIALMENU asked the
  BBS's database engine to close after a save, and again when you closed
  DIALMENU. The engine still counted a program as connected, so it put up one
  more box each time. DIALMENU no longer asks. It waits for the engine to close
  by itself.
- If the engine is still there 45 seconds after you close DIALMENU, you can now
  close it with one button. Before, there was only a message to wait. DIALMENU
  offers this only while no BBS and no other program is using the database.

## v2.5.1 (2026-12-29) 50 menu themes

New
- There are 50 menu themes now, 37 of them new: Biking, Running, Sports,
  Golfing, Bowling, Racing, Cars, Monster trucks, Boats, Flying, Railroad,
  Fishing, Dogs, Chickens, Cats, Horses, Camping, Gardening, Gambling, Arcade
  restoring, Music, Acting, Food, Beer, Chess, Pirates, Haunted house, Space,
  Construction, Tools, Tech support, Product support, Entrepreneur, Community
  club, Firehouse, Ham radio and Politics.
- Each new theme has drawings of its own on both sides of the title, its own
  colors and a frame that suits it, such as a strip of film, bricks, rope,
  piano keys or railroad tracks. The fewer options a menu has, the taller the
  drawings.
- Each has a logon screen that moves, too: a boat sails by, a truck jumps, a
  ghost floats past, bulbs run around, notes and bubbles rise.
- The Menu theme window shows the themes in six groups. Choose one group, or
  type what your BBS is about, such as cars, farm or halloween. Enter takes the
  first theme it finds, and Ctrl+F goes back to the field.
- 17 new frames and 37 new pictures in the lists Frame and Picture. Any picture
  goes with any frame and any colors.

Changed
- The small pictures of the themes show the title and the first options in their
  true shape, so the drawings are easy to recognize.

The 13 themes that were there look exactly as before, so nothing changes for
your callers until you pick another one.

## v2.4.1 (2026-12-28) Welcome to the Jungle: a new theme

New
- Theme number 13 is Jungle, made after Marc's BBS Jungle Online: a frame of
  bamboo poles, large green letters, palms on both sides, and vines with leaves
  and flowers. The fewer options a menu has, the taller its palms.
- The logon screen in this theme says "Welcome to the" on a wooden board, with
  the name of the BBS below it in brush letters. The palm moves in the wind,
  leaves fall, and a gorilla swings on a vine and blinks now and then.
- Pick Jungle, and "Jungle Online" is filled in as the heading of the menus and
  as the name on the logon screen, as long as you have no words of your own
  there. Type over it to change it.
- Its frame and its picture can be used in other themes as well: Bamboo in the
  list Frame, Jungle in the list Picture.

Changed
- The Menu theme window is a little taller, to make room for the new theme.

Fixed
- The picture in the Logon screen window left out the last lines of a tall
  screen, such as the question for the User-ID. Only the picture did; callers
  always got the whole screen.

## v2.3.1 (2026-12-28) Your logon screen, in the look of your menus, with a moving picture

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

## v2.2.3 (2026-12-28) A switch for the whole menu when callers come back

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

## v2.2.2 (2026-12-28) Menu themes: blocks and lines for every ANSI caller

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

## v2.2.1 (2026-12-28) Menu themes: one look for the whole BBS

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

## v2.1.2 (2026-12-28) See how much room a menu has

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

## v2.1.1 (2026-12-25) Colors, motion, and tooltips that help

New
- Look, on the toolbar (Ctrl+K). Eight color themes: Daylight, Midnight,
  Phosphor, Amber, Arcade, Sysop Blue, Sunset and Bubblegum, or follow the
  light or dark setting of Windows. Everything in this window works at once,
  and every effect below can be switched off or set there.
- The live preview types itself in like text over a modem, from 1200 bps to
  56k, with a blinking cursor and the look of an old monitor. While you edit
  it still follows at once, and lines that changed fade out softly.
- Module pages get a title card in the preview in place of an empty screen.
- Five modem lamps at the bottom right. MR: a menu tree is open. CD: the BBS
  is running. RD: the preview is reading. SD: changes to save. ER: problems.
  Click SD to save and ER to go to the next problem.
- How callers get here: module and file pages show the keys that lead there
  from TOP, pressed one after the other, and the /GO command.
- Page names decode out of line noise, every toolbar icon moves in its own
  way, switches slide, the Save button gleams while there is something to
  save, and a new or changed option lights up in the list.
- ANSI confetti after a save, and when the last problem is gone.
- New tooltips with a headline and the keys to press. Hold the mouse over a
  page, an option, a module or a problem to read about that one. A button
  that is gray says why it is gray.

Changed
- The headings Options, Modules and Problems stand on one line with the
  buttons beside them.
- Motion follows "Show animations in Windows" until you choose otherwise.
  In the background everything slows down to one step a second.

Good to know
- Messages, the About window and Windows' own file window keep their light
  colors in the dark themes.

## v2.0.18 (2026-12-25) One look, one order of steps

Changed
- Every field, list and button now has the same height, and every window the
  same margins, headline and button places. The page form stands in two equal
  columns, and the windows are drawn from one table of sizes.
- One order everywhere: what it is, where it goes, the text on the menu, the
  letter, the key, and what callers without the key see. The page form, the
  Add and option windows and the wizard use the same words for them.
- Buttons say what they do: Save and Don't save, Delete page, Turn off. There
  are no Yes and No questions left. For anything risky, Enter means Cancel.
- Opening, reloading, restoring or closing with changes always asks the same
  question: Save, Don't save or Cancel.
- A new option comes with a letter that fits its text and is free.
- The wizard asks what callers without the key see, with all three choices.
- At the first start the tour comes first, then the offer of the world map.

Fixed
- The wizard could change what callers without the key see for an option that
  was only being reworded.
- The problems list got a second scroll bar, sideways, when it filled up.
- In the modules window, the note about the last switch stayed below the list
  when you searched for another module.
- Making the window smaller left bits of the live preview on the page form.

For developers
- Every function in the source has a note, and DIALMENU.C and SKIN.H explain
  how to add a window that looks and works like the rest.

## v2.0.17 (2026-12-24) World map for RIP callers

- New: Tools, World map on the RIP welcome screen. The stock RIP screens show
  a world map from picture files that callers must have themselves. DIALMENU
  can have the welcome screen draw the map, so every RIP caller sees it, and
  can take it out again. It offers this once by itself.
- This is DIALICON 1.1.1 built in, with the same drawing. A map that DIALICON
  put in is recognized and never put in twice.
- Only the two RIP welcome screens in WGSMAJOR.MSG change, only while the BBS
  is shut down, and a copy is kept in DIALMENU\REVISIONS first.
- Tested with the real database engine for the first time, on Windows 11 and
  a copy of a real BBS folder: 13 saves, a restore, a module switch and the
  map. Every save read back right, and no engine stayed behind.

## v2.0.16 (2026-12-24) Tested on real Windows

- Fixed: after a switch in the modules window, Backspace and Ctrl+A did not
  reach the search box, so a new search was added to the old one.
- DIALMENU was operated on real Windows for the first time (Windows Server
  2025): the marks, a new page and a save, with a stand-in for the database
  engine. That is how this fault was found.

## v2.0.15 (2026-12-24) Marks what must stay on

New
- Every module is marked: Core (part of the BBS itself), Careful (something
  stops working or gets less safe without it) or Stock (came with the BBS).
  The reason is shown below the list. The lock and the warning sign are in
  the Modules list of the main window too.
- DIALMENU does not turn a Core module off, and asks before it turns off a
  Careful one. Type core, careful or stock to see only those.
- The marks come from what the modules say they need and from a new Major BBS
  v10 install. A module that needs another without saying so can't be seen.

Changed
- DIALMENU no longer forces the database engine (W32MKDE.EXE) closed when you
  close DIALMENU. Before, it did so after 2 seconds, but the engine needs
  about half a minute to finish. It is now asked to go and gets 45 seconds. It
  is forced only when you press the button for it, or when it still has the
  menu file after a save.
- The advice for Btrieve error 20 now starts with Run as administrator.

## v2.0.14 (2026-12-24) Module count in the footer bar

- The bar at the bottom of the window shows how many modules are active and
  how many are inactive, and follows every switch. Click it to turn modules
  on or off.

## v2.0.13 (2026-12-24) Clear revision numbers and a new installer

New
- Every build now has a number of its own. The third number is the revision,
  and it goes up by one with each installer that is handed out. You see the
  same number in the name of the Setup file, in Setup, in Windows Settings >
  Apps, in Help, About, in the manual and in these notes.
- Check for updates tells revisions apart: 2.0.13 is newer than any copy that
  only says 2.0.
- A new installer and uninstaller, with the Dialsoft logo animation. They
  check your folder as you type, say what goes and what stays, and list
  DIALMENU in Windows Settings > Apps.
- The logo also opens the program and the new About window. A click or a key
  skips it, and it stays away when animations are off in Windows.

Good to know
- The 12 builds before this one all called themselves 2.0. They are listed
  below as 2.0.1 to 2.0.12. If your copy says just 2.0, it is one of them.
- Not yet run on a live BBS. The save was tested on the stock menu tree with
  a stand-in for the Btrieve engine. Keep your own copy of WGSMENU2.DAT
  before the first save.
- The old Windows client tree in the same file is left exactly as it is.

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

## v2.0.12 (2026-12-24) Live preview

- A live preview beside the page shows what callers will see, updated with
  every letter you type and while you drag. Changed lines light up. Click an
  option in it to walk through the BBS as a caller does, or turn on No keys
  to see what a caller without keys gets. Your own ANSI screens and text
  files are shown too. A menu with the BBS's own display is a close likeness;
  the preview says so.

## v2.0.11 (2026-12-24) Turn modules on and off

- Turn modules on or off (Ctrl+T), in place of the BBS's own WGSDMOD. Every
  module has a switch. DIALMENU warns first when a menu or another module
  still needs the module, turns on what a module needs along with it, and
  switches nothing while the BBS runs.

## v2.0.10 (2026-12-24) Guided tour and wizard

- A guided tour explains what a menu tree is and what each part of the window
  does. It opens by itself the first time; Help, Take the tour shows it again.
- A step-by-step wizard for people who don't edit menu trees every day. It
  puts a module on a menu, makes a menu, shows a file, moves, changes or
  removes an option, and explains and repairs problems. It shows the menu as
  callers will see it before anything changes, and one Undo takes back a
  whole job.

## v2.0.9 (2026-12-24) Takes the database engine with it

- An engine (W32MKDE.EXE) that nothing uses is closed without asking after a
  save, when it keeps the menu tree from being opened, and when you close
  DIALMENU. Nothing is closed while a BBS is running on the PC or another
  program is using the engine.
- Fewer clicks: a good save shows in the bar at the bottom instead of in a
  message, and closing with unsaved changes asks one question.

## v2.0.8 (2026-12-24) Opening and closing of files checked

- The database engine is asked to close before it is ended.
- Checked that DIALMENU closes everything it opens: after every way a save, a
  restore or a load can end, no file, database engine or handle stays open.

## v2.0.7 (2026-12-24) A save leaves no engine running

- Fixed: the database engine that a save started could stay behind. That can
  stop the next BBS start with BTRIEVE OPEN ERROR 20.

## v2.0.6 (2026-12-24) Shortcuts

- The installer puts DIALMENU on the desktop and makes a Dialsoft group in the
  Start menu, with DIALMENU, its manual and the uninstaller. Uninstalling
  takes them away again.

## v2.0.5 (2026-12-24) Modern look and updates

- A clean, modern look: cards, icons, clear colors, sharp on high-DPI
  screens.
- DIALMENU keeps itself up to date: it looks for a new version when it starts,
  asks you, then downloads it, checks that it is the file Dialsoft published,
  installs it and opens again. Help, Check for updates looks right away; the
  check at the start can be turned off there.
- When a program from the BBS folder has the menu tree open, one click closes
  it and carries on with the save. DIALMENU knows whether the BBS is up.

## v2.0.4 (2026-12-24) One program

- Editor and checker are one program, DIALMENU.EXE. Double-clicking it opens
  the editor; the check is the Full check button (F9). The separate
  DIALEDIT.EXE is retired, and the installer removes it. Its revisions, log
  and settings are kept.
- When another program has the menu tree open, DIALMENU names it. Tools, What
  is using the menu tree? shows the same at any time.
- For nightly events: DIALMENU /NOOPEN works as before. To check another
  folder from the command line, add /REPORT: DIALMENU /REPORT C:\BBSV10.

## v2.0.3 (2026-12-24) Drag modules to a menu

- A list of every installed module, with the menus each one is on. Drag a
  module to the exact place on a menu where callers should see it.

## v2.0.2 (2026-12-24) Numbered copies of the menu tree

- DIALMENU keeps WGSMENU2.DAT as a numbered copy when you open it, before any
  editing, and before each save. File, Revisions lists them and brings any of
  them back.

## v2.0.1 (2026-12-24) A Windows menu tree editor

- The menu tree can now be edited in a normal Windows window while the BBS is
  shut down, in place of the text-mode editor that comes with the BBS.
  - The whole tree on the left, the selected page beside it. Change any
    field right there: name, type, title, module, command, file, screen,
    /GO, keys.
  - Drag pages and options to another menu or to another place on the same
    one. Hold Ctrl to show a page on both menus.
  - Add page makes the page and its menu option in one window, and suggests
    a name, a text and a free letter.
  - Renaming or deleting a page brings every menu option along.
  - Undo and redo, up to 200 changes. Search, and tooltips on everything.
  - Problems are listed as you work; double-click one to go to it.
- Saving is careful: it refuses while the BBS runs, writes only the pages you
  changed through the BBS's own database engine, reads everything back, and
  restores the old file if anything is off.
- The full check makes the same 34 checks as v1.0 and only reads.
- A new manual (PDF, F1 in the program).

## v1.0 (2026-12-21) First release

New
- Checks the whole BBS menu tree (WGSMENU2.DAT), both the terminal tree
  and the C/S (Windows client) tree, plus every module definition file.
- 34 checks in three levels:
  - Errors: options that go to missing pages or nowhere, duplicate option
    keys, missing parent pages, module pages whose module isn't installed,
    file pages whose file is missing, "/GO page" commands to missing pages,
    a tree with no TOP page, damaged page records, .MDF files with missing
    DLLs, duplicate module names, missing required modules, and damage in
    the Btrieve file.
  - Warnings: pages no caller can reach, disabled modules still on menus,
    options that loop to their own page, empty menus, missing custom menu
    screens, options with no description, odd characters, missing .MSG
    files, overfull text fields.
  - Notes: /GO-only pages, links to disabled pages, parents that don't
    list the page, untitled menus, case mismatches, modules no menu uses
    (the BBS won't load them), replaced modules.
- Report DIALMENU.HTM: verdict, findings with a fix for each, both menu
  trees as a color-coded outline (red = error, yellow = warning, blue =
  note, green = fine), and a module table showing missing DLLs. Tooltips
  on everything.
- DIALMENU.TXT: the same findings as plain text, to send for help.
- Read-only and safe: it reads WGSMENU2.DAT straight from disk with its own
  Btrieve reader, so it never locks or changes the file and the BBS can stay
  up. No Btrieve engine, runtimes or registry entries needed.
- Double-click to run from C:\BBSV10\DIALMENU; finds the BBS folder above it
  (or C:\BBSV10). Options: another folder or menu file, /NOOPEN for nightly
  events, /DUMP to list every page, /OUT and /TXT for report names.

Testing
- 589 checks on the real program: a fake BBS where every check must fire on
  the page built for it, a clean one where nothing may fire, a stock Major
  BBS menu tree, a planted broken link, damaged and hostile files, options,
  and proof that BBS files are unchanged afterward.
- The Btrieve reader is checked record by record against four real
  Btrieve 5 and 6 databases, then fed 7,300 damaged copies, all with memory
  error checking on.
- The Windows EXE runs under Wine against a fake C:\BBSV10.
