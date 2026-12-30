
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

