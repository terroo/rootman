# rootman
🎮 The entire distro hopping saga summed up in one game!

---

![Rootman The Dev](./rootman-09.png) 

---

**Rootman The Dev** is a 2D platform game developed in [C++](https://en.terminalroot.com.br/tags#cpp) using the [SFML](https://en.terminalroot.com.br/tags#sfml) library.

It tells the story/saga of a developer who sets out on a journey of migrating from [Windows](https://terminalroot.com.br/tags#windows) to [GNU](https://terminalroot.com.br/tags#gnu)/[Linux](https://en.terminalroot.com.br/tags#gnulinux) distros.

The game is made up of 10 levels, each representing an operating system and a specific graphical interface or window manager. To clear a level, you need to collect terminals and find the GNU, which only appears after you've collected at least 100 terminals.

Each level has enemies and challenges based on viruses, package managers, bugs, windows, faults, processes... everything related to that system. In the final battle, you also have to type commands in time to avoid taking damage.

You start on Windows (Windowsland), then move on to Ubuntu (Ubuntuland) and continue all the way to the end, with surprises along the way. At the end you see the result of completing this journey, but remember: the game isn't easy!

Before starting, choose the difficulty: **Easy**, **Medium** or **Hard**. The game is available in Portuguese, English and Spanish.

Every restore point you reach earns you an extra life.

---

## Rootman's Controls
1. **← →** make Rootman run, and **A / D** make him walk (tapping the left **Shift** swaps these keys);
2. **Space**, **W** or **↑** to jump (hold to jump higher);
3. **↓** or **S** to crouch;
4. **C** to punch (3 per level);
5. **X** to throw an object and send the enemy to `cat /dev/null > enemy` (3 per level);
6. **Z** to roll on the ground;
7. **↑ / ↓** (or **W / S**) to climb up and down ladders;
8. **M** turns the sound on/off and **Esc** opens the quit option.

To pause the game, just press **F2** or minimize the inner window, and to quit/close it, just click the **X** on the inner window.

You have 3 health points. Jumping on top of some enemies also defeats them.

---

## About the levels
### 1. Windowsland
Where it all begins. You'll run into bugs, recycle bins that throw trash, Clippy with his "tips", floods of error boxes and memory leaks. Messed up? Blue screen!

### 2. Ubuntuland
Ramps and tunnels, with the OOM Killer, fork bombs, the apt daemon, hopping Snaps, ghost processes, Apport and an Updater that comes crashing down.

### And after that?
That's a surprise! There are 8 more levels, and you only discover each one when you get there. Here's what we can reveal:

- cursed daemons blocking your way;
- musl and glibc fighting over who gets to corrupt your `malloc()` first;
- runaway forks, dangling pointers and a nice *segmentation fault* waiting for one false step;
- circular dependencies that keep multiplying while the build never finishes;
- an `rm -rf / --no-preserve-root` chasing after you (don't look back);
- firewalls that block everything and *jails* you can only fight your way out of;
- a horde of enemies that invert your controls, teleport and swallow whatever you throw;
- a 6-armed final boss who only respects those who know how to type the right command. `bash: command not found` will not be forgiven.

---

## Where to get it
> It's currently available only on **Itch.io**, but we're already working on bringing it to **Steam** and other platforms in the future.

<a href="https://cutt.ly/7yXIJfmB" class="btn btn-lg btn-danger btn-block my-2 py-3">
  <i class="fas fa-graduation-cap"></i> Buy on Itch.io
</a>

---

## Play The Demo
+ Download for Windows(.exe): <https://github.com/terroo/rootman/releases/download/appimage/Rootman-Demo-windows.zip>
+ Download for GNU/LInux(AppImage): <https://github.com/terroo/rootman/releases/download/appimage/Rootman-Demo-x86_64.AppImage>

---

## Check out some screenshots of Rootman The Dev
> The screenshots are in Portuguese, but keep in mind that the game can also be played in English and Spanish, so all the text will appear in the language you choose or the one detected by the game itself.

> Level 1 → Windowsland
![Level 1 → Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-01.png) 

> Pause screen in Windowsland
![Pause screen in Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-02.png) 

> When you lose all 3 lives in Windowsland
![When you lose all 3 lives in Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-03.png) 

> When you move on from Windowsland to Ubuntuland
![When you move on from Windowsland to Ubuntuland](/assets/img/gamedev/rootman-the-dev/rootman-04.png) 

> Unlocked levels menu
![](/assets/img/gamedev/rootman-the-dev/rootman-05.png)

> Level 2 → Ubuntuland
![Unlocked levels menu](/assets/img/gamedev/rootman-the-dev/rootman-06.png)

> Pause screen in Ubuntuland (it uses GNOME, but each level has its own specific desktop environment or window manager)
![Pause screen in Ubuntuland (it uses GNOME, but each level has its own specific desktop environment or window manager)](/assets/img/gamedev/rootman-the-dev/rootman-07.png)

> When you lose all 3 lives in Ubuntuland
![When you lose all 3 lives in Ubuntuland](/assets/img/gamedev/rootman-the-dev/rootman-08.png)

> SPOILER, this is a part of Gentooland, but it's definitely not one of the first levels! :)
![SPOILER, this is a part of Gentooland, but it's definitely not one of the first levels! :)](/assets/img/gamedev/rootman-the-dev/rootman-09.png)

