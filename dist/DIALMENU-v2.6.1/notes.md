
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

