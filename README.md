# Frostfall

A Christmas adventure for one or two players: a snowbound village, six wild regions, three dungeons
and one very long night.

![Frostfall Village, with its fountain, tree and snowman](pictures/village.jpg)

| Your computer | Download |
|---|---|
| **Windows** | [Frostfall.exe](https://github.com/damorrison/Frostfall-Download/releases/latest/download/Frostfall.exe) (193 MB) |
| **Mac** | [Frostfall-Mac.zip](https://github.com/damorrison/Frostfall-Download/releases/latest/download/Frostfall-Mac.zip) (145 MB) |
| With Godot 4.8 | [Frostfall.pck](https://github.com/damorrison/Frostfall-Download/releases/latest/download/Frostfall.pck) (94 MB) |

You do not need a GitHub account. This page only holds the downloads.

## The player's guide

[![The cover of the Frostfall player's guide](pictures/players-guide.jpg)](Frostfall-Players-Guide.pdf)

**[Read the player's guide](Frostfall-Players-Guide.pdf)** (PDF, 16 pages, 7 MB). It is written for
children: choosing a hero, the keys, how to win a fight, where to go at each level, how to beat every
boss, and a checklist to print and tick off. To keep a copy, open it and press the download button.

The newest version is **1.3.0.2**, with several heroes to choose from, treasure you roll for together, gear with levels, and a list of open games to join. If you have an older one, download
the game again and replace it:
both players need the same version, and your heroes are kept.

## Pictures

| Candycane Vale | Gingerbread Hollow |
|---|---|
| ![A ranger among giant lollipops](pictures/candycane-vale.jpg) | ![A path between autumn trees to a gingerbread camp](pictures/gingerbread-hollow.jpg) |
| **Aurora Tundra** | **Old Scorch, in the Sunken Bakehouse** |
| ![A mage under the northern lights](pictures/aurora-tundra.jpg) | ![A knight fights a walking oven that breathes fire](pictures/old-scorch.jpg) |

**The Long Night**

![A mage's ice bursts round a tall, crowned shadow](pictures/long-night.jpg)

## Getting it and playing together

Two players, on Windows or Mac. Both need the **same version**, all four numbers of it: it is shown at the bottom of the
first screen.

### Windows

1. Download `Frostfall.exe` and double-click it. There is nothing to install.
2. Windows may say **"Windows protected your PC"**, because the game is not from the Microsoft Store.
   Choose **More info**, then **Run anyway**. Only do this with the file from the person who made it.
3. If Windows Firewall asks, allow it on **private networks**. Without that nobody can join your game.

### Mac

1. Download `Frostfall-Mac.zip` and open it, then drag **Frostfall** into Applications.
2. Open it once. macOS will refuse, because the game is not from the App Store.
3. Go to **System Settings > Privacy & Security**, scroll down, and choose **Open Anyway** by Frostfall.
4. If it asks to find devices on your local network, choose **Allow**.

### Playing together

- Both on the **same home Wi-Fi**. School Wi-Fi often stops devices from reaching each other.
- One presses **Host for two**. The other presses **Join the other player** and picks the game from
  the list. If it isn't there, type the address shown on the first screen and press **Connect**.
- Two players to a game. A third is told that it is full.
- **Play solo** needs no Wi-Fi at all.

Your heroes are saved on your own computer, up to six of them. Take any one into a friend's game: what it
earns there comes home with you.

### The other way: with Godot

`Frostfall.pck` is the whole game in one file, the same for Windows and Mac. It needs Godot to open it,
which is free. Use this only if the files above will not run.

1. Get **Godot 4.8** (the standard one, not .NET) from <https://godotengine.org/download/archive/4.8-stable/>
   and unzip it. It must be 4.8. On a Mac, drag it into Applications.
2. Put `Frostfall.pck` in your Downloads folder.
3. On a Mac, open **Terminal** and paste:

       /Applications/Godot.app/Contents/MacOS/Godot --main-pack ~/Downloads/Frostfall.pck

   On Windows, put the Godot program in Downloads too, open **Command Prompt** and paste:

       cd %USERPROFILE%\Downloads
       Godot_v4.8-stable_win64.exe --main-pack Frostfall.pck

Double-clicking `Frostfall.pck` does nothing by itself.

## Credits

Made with [Godot Engine](https://godotengine.org/license), under the MIT licence. Copyright (c) 2014-present
Godot Engine contributors. Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur.

Character base by Kay Lousberg (KayKit). Sounds by Kenney and others, and boss music by Juhani Junkala, from
OpenGameArt. All of these are CC0.
