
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

