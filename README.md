# The bounties
Every Boss Blind in Balatro pays its own bounty. Beat the boss, and Cash Out opens a small pack holding that boss's reward.
# Install Balatro Mods on Linux Mint Steam

This will probably work on other distributions.  I'm not an expert on 
Balatro or installing mods, this is just how I figured out how to setup my system.

## Note

I do not know how to mod the GOG version after going back and forth with a troll I will not spend any of my time trying to figure it out, sorry.  I do not use GOG and I do not have a sus copy of the game to experiment with and try to figure it out.

## Install Requirements

    sudo apt install git unzip wget curl

## Install Balatro

If you're doing a clean install, follow this.  If you're already installed just add the Launch Options at #4, 
then skip to **Make Temp Path** below.

1. Open Steam
2. Select Balatro
3. Click Gear Icon then Properties
4. General -> Launch Options: `WINEDLLOVERRIDES="version=n,b" %command%`
5. Click Install button
6. Wait...
7. Click Play
8. Open Balatro
9. Close Balatro
10. Yes, you have to do this once to setup mods.

## `$ROAMINGPATH`

    # find your Roaming/Baltro path and go there
    ROAMINGPATH=$(find ~/ -name "Balatro" | grep "AppData/Roaming")
    mkdir $ROAMINGPATH/Mods
    
    # add to your .bashrc for future use
    echo "export ROAMINGPATH=\$(find ~/ -name \"Balatro\" | grep \"AppData/Roaming\")" >> ~/.bashrc
    
    # optional: link ROAMINGPATH
    # Your link can be whatever, this is just what I use.
    ln -s $ROAMINGPATH ~/Downloads/0MODS

## Download Latest Lovely

    cd ~/Downloads
    # LATEST currently does not work as of 2026 Sept 25
    #LATEST=$(curl -s https://github.com/ethangreen-dev/lovely-injector/releases |grep lovely-x86_64 | head -n1 | sed -e 's/.\+href="//' | sed -e 's/".\+//')
    #wget $LATEST
    # Get 0.9.0
    wget "https://github.com/ethangreen-dev/lovely-injector/releases/download/v0.9.0/lovely-x86_64-pc-windows-msvc.zip"
    unzip lovely*
    rm lovely*
    # move version to your common/Balatro path
    mv version.dll ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Balatro
    # LATEST renames version to winmm.dll, leaving this here to update for later.
    # mv winmm.dll ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Balatro

## Install smods

    mkdir $ROAMINGPATH/Mods
    cd $ROAMINGPATH/Mods
    git clone https://github.com/Steamodded/smods.git

## Install mods

Download any mod and extract it to your `$ROAMINGPATH/Mods/` path.

## Run Balatro

Should show a command line and some other loading stuff.

## Mods

### Permissions

A lot of the mods out there are setup for Windows, sometimes the permissions are set oddly.  You'll want directories set to `755` and files set to `644`.  You can generally fix the permissions like:

    find ~/Downloads/Balatro_Mods/ -type d -exec chmod -v 755 {} \;
    find ~/Downloads/Balatro_Mods/ -type f -exec chmod -v 644 {} \;
## Installation for windows systems
This video right here helped me for windows (https://youtu.be/Ldbd94HM8hg)
## What This does

Each boss will always pay the same bounty, so the boss that you face will always give the same reward. Bounties also stack: if you beat the same boss twice, you get its reward, twice.

| Boss | What the bounty does |
|---|---|
| Amber Acorn | Duplicate a joker of your choice (must have space) |
|Cerulean Bell | Choose a card and make 3 copies of it|
| Crimson Heart | Make a Joker you choose Negative|
| The Arm       | In the next blind you play, every hand played gains +1 level|
| The Club      | Every Club in your deck gains +20 Chips, permanently|
| The Eye       | +1 level to every poker hand|
| The Fish      | A free Mega Arcana Pack|
| The Flint     | Choose a poker hand: double its level and its current Chips and Mult|
| The Goad      | Every Spade in your deck gains +20 Chips, permanently|
| The Head      | Every Heart in your deck gains +20 Chips, permanently|
| The Hook      | Choose up to 2 cards from your deck and destroy them|
| The House     | A free Mega Standard Pack|
| The Manacle   | +1 hand size|
| The Mark      | Every Jack, Queen and King in your deck gains +2 Mult, permanently|
| The Mouth     | The hand type you played gains +2 levels|
| The Needle    | +1 hand, permanently|
| The Ox        | +$5 maximum interest per round (interest cap +$25)|
| The Pillar    | Every card you played against The Pillar gains +20 Chips, permanently|
| The Plant     | Every Jack, Queen and King in your deck gains +20 Chips, permanently  |
| The Psychic   | +1 card slot in the shop|
| The Serpent   | Add 3 cards to your deck, and choose each one's Enhancement|
| The Tooth     | Get back double the money The Tooth took from you|
| The Wall      | Every later blind needs 10% fewer chips (repeats multiply)|
| The Water     | +1 discard, permanently|
| The Wheel     | A Negative Oops! All 6s|
| The Window    | Every Diamond in your deck gains +20 Chips, permanently|
| Verdant Leaf  | +1 Joker slot|
| Violet Vessel | A Negative The Soul, and the Legendary it makes is Negative too|

## How it works

- **The bounty pack opens at Cash Out after Boss Blind**, before the shop. The Cash Out button turns red and says "+ Bounty" when one is waiting. Take the card to apply it, or Skip to give it up.
- **Choosing screens.** The Hook, Cerulean Bell, The Flint and The Serpent all open a screen when you press the "use" button, pressing Back closes the window without using it.
-**Amber Acorn and Crimson Heart** act on the Joker you have highlighted: click a Joker, then press Use. Amber Acorn needs a free Joker slot, and its copy is never Negative.
- **The Serpent's 3 cards** get a random rank and suit when you beat it. The screen shows each card before you pick its Enhancement.
- **Violet Vessel's Soul** can be used with a full Joker row. A copy of it (for example from Perkeo) is a normal Negative The Soul.
- **Deck-wide bounties** (the suits, The Mark, The Plant) apply to the cards you own when you take them. Suits go by the card's printed suit and faces by rank, so Wild Cards, Smeared Joker and Pareidolia don't stretch them. Stone Cards are skipped.
- **The Arm's levels** skip any hand the next boss debuffs.
- **Disabled bosses still pay.** If Chicot or Luchador disabled the boss, The Mouth levels the last hand you played, The Tooth pays double what it took ($0 if nothing), and The Pillar still pays for the cards you played.

Heres the video https://youtu.be/nKoRF92QHnc
### Config
- **enable boss bounties** (on by default).
- **Test mode** (Usually off by default). 

## License

Mit
