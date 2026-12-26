<p align="center"><img src="images/logo.png" width="440" alt="League of Poop"></p>

<p align="center">
A small team battle game for Windows. Six champions, three altars, one very large swamp giant.
</p>

<h3 align="center"><a href="https://github.com/flaxxie123/League-of-Poop-Releases/releases/latest">Download the newest version</a></h3>

<p align="center"><img src="images/champions.jpg" width="800" alt="The six champions in front of their base"></p>

## The game

- **Teams of one to three:** normal matches, or ranked 1v1, 2v2 and 3v3 with nine ranks
- **Six champions**, each with four spells, a passive and their own sounds
- **A forest map** with two lanes, a jungle, altars to take and the Bogwarden to kill
- **A shop with 45 items** that recommends what fits your champion
- **Bots** fill the free places, and the practice tool lets you try everything alone
- **Accounts** with a profile, match history and leaderboards

> This is an early version. The numbers are not balanced yet, and the models of the jungle monsters are temporary.

## Play

1. Download `game-….zip` from the [newest release](https://github.com/flaxxie123/League-of-Poop-Releases/releases/latest) and unpack it to a folder of its own.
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

## Updates

The game looks for new versions here, and a button at the top left installs them. The server and all players need the same version.
What is new is in the game and on the [releases page](https://github.com/flaxxie123/League-of-Poop-Releases/releases).

## Something wrong?

[Tell us here](https://github.com/flaxxie123/League-of-Poop-Releases/issues). Write what you did, what happened and which version you have. Never send your password or anything from `ServerData`.

---

League of Poop is a hobby project. It is not made, supported or approved by Riot Games, and has nothing to do with League of Legends.
