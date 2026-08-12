# Moligon releases

Release artifacts for **Moligon**, a personal AI assistant for Windows.

This repository holds installers and the update feed (`latest.json`) only — no source code.
It is public because the in-app updater downloads these assets anonymously; a private
repository's release assets require authentication.

Every installer is signed with a minisign key and verified by the app against the public
key compiled into the binary.