# Leaguefork

A small team battle game for Windows: 1v1, 2v2 and 3v3 with six champions.
This page only has the finished game. **[Download the newest version](https://github.com/flaxxie123/Leaguefork-Releases/releases/latest)**

> Early version: all matches are on a test lane until the real map is finished, and the numbers are not balanced yet.

## Play

1. Download the `game-….zip` file and unpack it to a folder of its own.
2. Open `server.txt` and write the address of the server in it. Ask the person who runs the server.
   On the server's own computer it is `127.0.0.1`.
3. Open `Play.bat`. The first time, choose a name and a password and press "Create account".

You need 64-bit Windows 10 or 11. The game is not signed, so Windows can warn you the first time.

## Run a server

One computer runs the server for everybody.

1. Open `Start server.bat` and leave its window open. It shows the addresses for `server.txt`.
2. When Windows asks, allow the program in private networks.
3. To play over the internet, open the UDP ports 7770 to 7778 in the router of that computer.

**Never share the folder `ServerData`.** It has the accounts and the secret key of the server.

## Updates and patch notes

The game looks for new versions here. When there is one, a button at the top left installs it.
The server and all players need the same version.

Every release has its own patch notes, and the main page of the game shows them.
All versions are on the [releases page](https://github.com/flaxxie123/Leaguefork-Releases/releases).
