# Two Seats

A survival and deception game for exactly three friends, on Windows. Your ship breaks up over an alien planet. Two of you
want to rebuild it and leave. The third was infected in the crash, and only that player knows.

**[Download the game](https://github.com/SoulTQ8/two-seats-game/releases/latest/download/Two-Seats-windows.zip)** (60 MB, 64-bit Windows)

## Start it
1. Unzip the whole folder anywhere and open `Two Seats.exe`. There is nothing to install. Keep `Two Seats.pck` beside it.
2. Windows may say "Windows protected your PC", because the program isn't signed. Choose **More info**, then **Run anyway**.
3. Your graphics need to support Vulkan, which most PCs from the last eight years do. If the game runs slowly, pick Medium or
   Low in Settings.

## Try it alone first
Choose *Practise with two bots* in the main menu. It is a whole match on your own PC, a good way to learn before you play with friends.

## Play together
You need three players with the same version. The game has no voice chat, so use your own call.

**If you are joining**
1. Copy the whole message the host sent you.
2. Type your name in the main menu, choose *Join a match*, then *Paste the invite*. That's all.
3. Without the message, pick the host's name from the list and type the password, or choose *Type an address instead*.

On the same home network as the host you can skip the address: their name is already in the list.

**If you are hosting**
1. Choose *Host a match*, then type your name and a password. Don't use a password you use anywhere else: it isn't encrypted
   on its way.
2. If Windows asks, allow Two Seats through the firewall, including on public networks. It asks again for every new version,
   because that is a new folder. If you press Cancel, friends can't get in.
3. In the lobby, press *Copy the invite* and send it to your two friends. It holds your home internet address and the password, so
   send it privately and don't post it.

**If a friend can't get in**, the host's router didn't open. Either open UDP ports 24565 and 24566 to the host's PC, or all three
install the same virtual LAN, such as Tailscale, ZeroTier or Radmin VPN, and type the address it shows for the host's PC.

If someone drops, the match pauses for up to 5 minutes. Their game goes back in by itself; if it can't, they choose *Rejoin the match you left* and get the same role back.
The match runs on the host's PC. If the host's game closes, the others wait too, and the host can rejoin the same way.

## How to play
- **Follow the marker.** It always points at something useful to do next, and the plate under the clock says what. Settings can turn it off.
- **Gather** in the five zones, **craft** the missing parts at the bench, **fit** them to the wreck. Only two
  seats still work. Two of you sit down, each confirms the other, and you hold out for a 20-second countdown.
- **Watch your health, oxygen and food.** Creatures and vents take health, storms and bad air take oxygen, heat takes food. If any
  of them runs out you pass out, and wake at the wreck a minute later without what you carried. None of that can kill you.
- **Health comes back by itself** once nothing has hit you for 5 seconds.
- **Your tool kills creatures.** A skitter takes 2 swings and a brute takes 7. Step back when one rears up and it misses. Another
  one digs itself out about a minute later.
- **The infected player** can fake repairs, spoil refills, black out the wreck and lure creatures. Its energy takes 8 minutes to fill,
  and then it can kill once. A 15-minute match has time for one kill.
- **Stop the alien** by accusing someone at the wreck, where a yes from the third player locks them in a pod outside for 40 seconds, or
  by crafting a gun. It has one shot. The game never tells you whether you were right about the pod.
- **On your call**, if you pass out or die, don't say what happened. The others have to find out.
- The clock counts down from 15 minutes to the final storm. If the ship is still there, the alien wins.
- When it is over, choose *Play again* to start another match with the same three. Who is infected is drawn again.

| Key | Does | Key | Does |
|---|---|---|---|
| W A S D, mouse | Move and look | Q | Ping |
| E | Use, gather, repair | Z X C V | Wave, point, cheer, shrug |
| Click | Swing the tool or shoot | G | Accuse someone at the wreck |
| Tab | What the ship still needs | | |
| Space | Jump | | |
| 1, 2 | Tool, gun | Esc | Menu and settings |

## Settings
Low, Medium and High graphics, full screen, sound, music and mouse speed. They are kept in `%APPDATA%\Godot\app_userdata\Two Seats`.
To remove the game, delete its folder, and that one if you like.

## Credits
Everything you see was made for this game. The effects were cut from CC0 recordings, mostly from Freesound, and the music was
written for the game and is played on recorded notes from VSCO 2 Community Edition by Versilian Studios (CC0). Every recording
is listed with its maker and page in `Sound sources.txt` in the download.

Made with [Godot Engine](https://godotengine.org/license), used under the MIT licence. Its full text and those of the libraries inside it are in `Licences.txt` in the download.
