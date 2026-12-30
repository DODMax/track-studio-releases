# Track Studio

A Mac app that shows which tracks are missing from your Spotify playlists, gets them, and adds
them to the right rekordbox playlist.

**You need** a Mac with Apple silicon and rekordbox 6 or 7.

## Install it

1. Get the newest zip from [`releases`](releases) and double-click it. Move the folder somewhere it
   can stay, such as Documents.
2. Open Terminal. Type `bash` and a space, drag `install.sh` from the folder into the window, and
   press Return. It downloads a few hundred MB.
3. When it says Done, press ⌘Space and type "Track Studio".

If it asks for the Command Line Tools, run `xcode-select --install` and start step 2 again.

The app updates itself from here afterwards: `stable.json` says which version is newest.
