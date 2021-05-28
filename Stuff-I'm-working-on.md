# Memory card issues

## Rainbox Six 3

Stuck on detecting memory card. Might or might not be memory card related, as mcserv commands are executed

## Xyanide - Resurrection

Fails to save game on non-unix system, as memory card path contains invalid characters.

## Shining Force EXA

Stuck on loading savegame when a savegame exists.

## Saint Seiya - The Sanctuary

Fails to save and load, due to `ReadFile2Async` and `WriteFile2Async` not being hooked (LibMC2 problem).

Also does some unknown DMA channel register writes (SIO2 in and out) :

```
Unknown DMA channel register write at 0x1F801540.
Unknown DMA channel register write at 0x1F801544.
Unknown DMA channel register write at 0x1F801548.
Unknown DMA channel register write at 0x1F801550.
Unknown DMA channel register write at 0x1F801554.
Unknown DMA channel register write at 0x1F801558.
```

## Silent Hill 3

![Screenshot from 2021-05-10 23-04-36](https://user-images.githubusercontent.com/1338408/117725263-2fa67f80-b1e5-11eb-8fe9-345d8fa9f33d.png)
![Screenshot from 2021-05-10 23-06-36](https://user-images.githubusercontent.com/1338408/117725264-303f1600-b1e5-11eb-9057-6ccddd4e8232.png)

Fails to properly save or load system data. Probably also in-game saving, but I did not check (game runs awful on my PC).

Its probably worth a shot to check a valid savegame against what Play! writes, and see where they differ.

**2021-05-10:** 

The game fails to write `icon.ico` and `icon.sys`. If these files are copied over from a PCSX2 memcard, the game can correctly load the system data. So - the actual system data save is correct, but the game stops writing savegame data to early.

## OPL

Can't save settings to memory card. The app correctly detect the memory cards, and creates the OPL folder on the memory card. However, it does not save any file.

Looking at the source, it seems something is fishy in regards to `mcMkDir`.

# Rendering junk

## Harvest Moon - Save the Homeland

![Screenshot from 2021-05-08 23-34-58](https://user-images.githubusercontent.com/1338408/117554215-85005680-b056-11eb-9034-fb186deb8e97.png)

Landscape renders correctly, but all characters are all black. On a side note, sound is horribly broken.

I have a hunch what the problem is, but no clear idea whats causing it. Characters in the game are rendered with a black silouette for a artistic effect.
Looking trough the draw kicks in the frame debugger, it can be seen that the characters are actually drawn correctly first, and then "over-drawn" with black.

It looks like a depth issue, but the Z values of the geometry are correct, and the depth test is set up as one would expect. The values are way apart too,
so its probably also not a simple rounding error. Could be related to the DBZ Budokai black overlay during the intro cinematic (see below).

## Sohn des Nichts by Neoscientists (Homebrew)

Source: http://www.pouet.net/prod.php?which=18747

Just renders a black screen. Later it renders a yellow-brownish box. I haven't looked deeply into it yet, but looking at the frame dump the draw list seemed fine.

## Mafia

![Screenshot from 2021-05-08 23-48-14](https://user-images.githubusercontent.com/1338408/117554429-e2e16e00-b057-11eb-9d97-aa59a238180f.png)
![Screenshot from 2021-05-08 23-48-00](https://user-images.githubusercontent.com/1338408/117554428-e2e16e00-b057-11eb-8256-6314786519b8.png)

Only UI is rendered. All 3D geometry is all-black. Frame-debugger revealed that ST values are all `0.0`. They are provided via path 1, so a VIF or VU issue is probable. I did see a few quirks in VIF code.

## Pixel offset madness

**Lego Star Wars, Suikoden, Ring of Red, etc.**

**PARTIALLY FIXED - pending merge:** https://github.com/jpd002/Play-/pull/897

![](https://user-images.githubusercontent.com/1338408/80894736-115a9980-8cde-11ea-9eac-5131eda688f1.png)
![](https://user-images.githubusercontent.com/1338408/80894769-7f06c580-8cde-11ea-9854-866d48e793a0.png)
![](https://user-images.githubusercontent.com/1338408/80894819-00f6ee80-8cdf-11ea-8ba6-829e5c814ff5.png)

## Junk buffer 1 (Lego Star Wars)

Strange, black overlay in the background. Debug mode reveals its using a PSMZ24 format for a pixel buffer. DBZ Budokai Tenkaichi 2 does, too - but with no visual impact (as opposed to Lego Star Wars).

![](https://user-images.githubusercontent.com/1338408/80894770-8037f280-8cde-11ea-8c96-66b80a11f54d.png)

## Reading CLUT from framebuffer (DBZ Budokai Tenkaichi 2)

This game does something nifty. It renders something to a framebuffer, and then uses that as a CLUT texture for rendering the character models.

Problem is, the data written to the framebuffer never propagates back to Play's memory, and as such is unavailable when the CLUT information is required.

I suspect we need a mechanism to write back the framebuffer to its bufPtr in Play's memory. But how and when are left to figure out. Maybe some `glReadPixels` magic?

![](https://user-images.githubusercontent.com/1338408/80925096-70c3b280-8d8d-11ea-8c00-8aca49a6edce.png)

**2021-03-27:**

Implemented a POC with `glReadPixels`, but its **very** slow, to the point of making the game unplayable.

## Black-overlay (DBZ Budokai 1 story intro)

There is a short scene in the DBZ Budokai intro (in-game, not the intro before the title screen), where all non-character models are rendered way to dark.

The issue is that there is a black overlay being renderer over the scene, before rendering the character models. Judging by the frame debugger, Play! is - for all intents and purposes - rendering correctly. But its obviously not correct, so something is wrong.

Since the black overlay has a huge Z value, I presume some kind of depth test failure. But the depth test in that case is set to always pass (hence its drawn on top).

![](https://user-images.githubusercontent.com/1338408/80925095-6f928580-8d8d-11ea-8993-9f451c4f366f.png)

**2020-05-04**: 
bobert was able to narrow it down: https://github.com/jpd002/Play-/compare/f09c4d5...5ee061a

***

# Startup failures

## Darkwatch
## Guitar Hero 3
## Tomb Raider - Underworld
## Tony Hawk's Underground

Nothing, black screen.

## Gungrave Overdose

Black screen after logo cinematics.

iop_cdvdfsv logs `Unknown stream command used.`

## Juiced 2

Stuck on loading screen.

## Test Drive Unlimited

Takes forever to load, then stuck.

## V-Rally 3

Segfaults the emulator - wow.

## Onimusha 2

Gets stuck after recap-cinematic.

## Constantine

Requires OpticalMediaDevice to implement GetDirectory.

## Harvest Moon - A Wonderful Life

![Screenshot from 2021-05-11 09-55-57](https://user-images.githubusercontent.com/1338408/117779630-25b16a80-b23f-11eb-9390-b3a9fb4b7798.png)
![Screenshot from 2021-05-11 09-43-00](https://user-images.githubusercontent.com/1338408/117779627-2518d400-b23f-11eb-840b-aa9cccbd4f92.png)

Stuck on loading screen. Just before the logos, it complains about a missing controller. So might be related to Sims down below.

## Sims Castaway: controller issues

![Screenshot from 2021-05-08 23-52-20](https://user-images.githubusercontent.com/1338408/117554523-83d02900-b058-11eb-8598-9fae88dc3ff1.png)
![Screenshot from 2021-05-08 23-52-43](https://user-images.githubusercontent.com/1338408/117554524-8468bf80-b058-11eb-88e5-81be8f82103c.png)

The EU version goes into language selection, but does not accept any controller input. The US version gets stuck on prompting to connect a controller.

## Project: Snowlind

Segfault during start. It happens while it tries to change to the idle thread, but it seems to not exist.

**2021-03-27:**

The game over-rides the ID for the emulators idle thread with junk. After implementing a hack to prevent that, the game starts up, and kinda goes in-game.

## Star Wars The force unleashed

![Screenshot from 2021-05-08 23-48-59](https://user-images.githubusercontent.com/1338408/117554450-0f958580-b058-11eb-89d5-2b879e0c249f.png)

Sends garbage Sif RPC, which trips asserts in debug mode. Without debug mode, it is stuck after the RPC. Correlation?

**2020-11-04:**

Not actually a garbage RPC. The game tries to call a command, but the command buffer is not initialized (and never is). The game also seems to depend on the correct implementation of `sceSifInitCmd`- altho its unclear if this is the reason for the hanging loading screen. 

**2020-11-06:**

Implemented a hack for the uninitialized command buffer - no dice.

## Aura for Laura by SoopaDoopa (Homebrew)

Source: http://www.pouet.net/prod.php?which=10435

Exhibits multiple problems:

1. Is dependent on correct CSR read behavior (hardware test revealed all w-only addresses are actually CSR)
2. IOP padman is missing calls for `0x8000010B` (GetPortMax), `0x8000010C` (GetSlotMax) and `0x80000104` (InfoMode)
3. Depends on the tentative SPU lib under `rom0:OSDSND`

I was able to fix or stub these. Forever, the demo then finally hangs on a `WaitSema` call inside `SifBindRpc`. I have
no clue yet, why its not getting signaled. I tried to nudge (hack) the thread handler a bit, but no luck.

![](https://user-images.githubusercontent.com/12406705/48300206-92feac00-e4d9-11e8-8260-8a1a4a17594a.png)

**2021-03-27:**

The `WaitSema` call was due to the demo waiting to register with the OSDSND rpc server. After stubbing or adding an extracted version from a bios, the demo actually starts.

Rendering is broken on OpenGL, and kinda works on Vulkan.

# Game crashes, etc.

## Final Fantasy X-2

Lockup after tutorial battles.

# Broad scope

## Random slowdowns

**Ring of Red (intro!), DBZ games, Final Fantasy X-2 (first battle)**

There are some games, which seem to suffer especially from random slowdowns. It was suspected, that its a case of massive JIT block recompliation. If so, how can we lessen the effect?

This topic needs more investigation, and I have no idea how to narrow down the root cause better.

## Path 3

**Burnout 3, Lemmings, Suikoden 5, Final Fantasy X-2 (FMV)**

It sucks.

Its a very complicated topic, and hard to get right. I wonder, how one could make baby steps in the right direction, without breaking other stuff. Maybe a first step would be a proper FIFO implementation?

## VU stuff

Need to get my hands on a few games which are less forgiving here, and tinker around with the VUs.

**2020-05-16:** Got myself God of War, it has a very obvious VU problem.

***

# Done stuff

## Rez

Stuck while creating initial save game.

The game does create the save game file, and immediately checks afterwards if it was indeed created via `CMcServ::GetDir`, given the full path of the
file just created (instead of just the dir) - which should be perfectly fine. The root issue is that the path matcher does not account for that.

POC: https://github.com/kernle32dll/Play-/commit/73b251d679524f13d2b55723d6e5d02e5e2a38df

**2021-05-21:**

Jean made a proper fix: https://github.com/jpd002/Play-/commit/4753b942403bf8d639fd25f3dccf732d05e4aac5

## Resident Evil 4

![Screenshot from 2021-05-08 23-42-40](https://user-images.githubusercontent.com/1338408/117554314-2a1b2f00-b057-11eb-84ac-b1ef341e2b31.png)

Fails to save. Successfully opens the save game file for writing, but then calls an unknown method `0x1B` on `mcserv`.
I have no clue at all, what this method is supposed to do.

**2021-05-10**:

Saving was fixed by https://github.com/jpd002/Play-/pull/1056, and loading them via https://github.com/jpd002/Play-/pull/1054. The former took some time to figure out, but eventually I stumbled across [this page](http://lukasz.dk/mirror/cdvdmania/mcserv.html), which revealed the calls purpose.

## God of war (PAL)

Without debug mode: Reaches menu (with polygon explosions), but hard crashes Play! when trying to start a game.

![](https://user-images.githubusercontent.com/1338408/80962276-0bafa180-8e0d-11ea-95e6-b270fc58bcaf.png)

With debug mode: Trips an assert due to a faulty VIF command (also trips several Mc2 related asserts beforehand, too). Dobie does not moan (there is a die for invalid commands), so I presume there is some logic error in the VIF unpacking logic.

**2021-03-27:**

There was major progress on the game, I don't bother for the moment to work on this.

## Audio de-sync (DBZ Budokai 1)

Might be a PAL-only issue (50 vs 60 hz), but the audio during any cinematic de-syncs pretty quickly.

Its hard to tell by [literalmente-game's compat report](https://github.com/jpd002/Play-Compatibility/issues/660), but audio does seem to not de-sync for him. And he is testing the NTSC release.

**2020-05-03:**

Confirmed to be a PAL-only issue.

**2021-03-27:**

Fixed, as PAL games now run correctly in 50fps.

## Enter the Matrix

Locks up during opening logo cinematic. Mashing `start` lets one skip the cinematic (and some afterwards), but the final cinematic before the menu is not skipable.

The actual reason for the cinematic to get stuck is the game waiting for the IPU_CTRL ECD (error code) register to be set. Which never happens.

**2020-11-29**: DONE via https://github.com/jpd002/Play-/pull/982

The ECD was a false lead. What actually happens is that the game starts a DMA to the IPU with a QWC of 0. The behavior for 0 QWC is not intuitive (nor documented), and we got it wrong. When a "normal" (as in not "source chain") DMA transfer is executed, the console always transfers at least 1 QW - regardless of the content of the counter. As it decrements the counter afterwards, this actually causes the counter to underflow to `0xFFFF`, which causes the DMA to not stop. This game mitigates this by setting the QWC every frame.

## Star Wars Racer Revenge

Stuck after Lucas Arts logo. Did work (get into menu) at some time with Play.

**2020-07-13:** Mashing X lets one skip the intro, and get into menu. Still no dice getting into an actual race.
Also, everything is quite fragile. Selecting a different racer can crash the game.

On the topic of hanging after Lucas Arts logo. The following is spammed into stdout on completion: 
```
PSXMpegInputBuffer::NoDataAvailable : End of mpeg stream reached!
```

Maybe worth taking a look into mpeg code.

**2020-11-29**: DONE - see `Enter the Matrix` above

## Mafia savegame saving failure

Mafia hangs when trying to save a profile. It successfully creates `icon.sys`, but then hangs after opening `mafia.ico` for writing.

**NOTE: This half-saved game crashes Mafia on a restart, as it has no code for handling broken saves!**

```
GetInfo(port = 0, slot = 0, wantType = 1, wantFreeSpace = 1, wantFormatted = 1, retBuffer = 0x0050D3C0);
GetInfo(port = 0, slot = 0, wantType = 1, wantFreeSpace = 1, wantFormatted = 1, retBuffer = 0x0050D3C0);
GetDir(port = 0, slot = 0, flags = 0, maxEntries = 99, tableAddress = 0x00551780, name = '/*');
GetInfo(port = 0, slot = 0, wantType = 1, wantFreeSpace = 1, wantFormatted = 1, retBuffer = 0x0050D3C0);
Open(port = 0, slot = 0, flags = 64, name = 'BASLUS-20671PHXRISQ');
Open(port = 0, slot = 0, flags = 515, name = '/BASLUS-20671PHXRISQ/icon.sys');
Write(handle = 0, nSize = 0x000003C4, bufferAddress = 0x005530A0, origin = 0x00000000);
Close(handle = 0);
Open(port = 0, slot = 0, flags = 515, name = 'BASLUS-20671PHXRISQ/mafia.ico');
```

Stdout reveals that some assert in a IOP module is tripped, which explains the hang.

```
Assert in "LSI_MCard.cpp" at line 1134
(g_icon[g_icon_iter]) == FALSE
```

**2020-11-11**:

Finally made some progress.

Firstly, it does not lock up in an IOP module, but EE code. To be precise, it enters an infinite loop after after failing a check at `0x00493154`.

The game checks for something at `0x4e4448` + some offset (basically array access, aka `g_icon[g_icon_iter]`) to be non `0`. From my debugging I deduced it fails when the offset is `0`, thus `0x4e4448` is the interesting memory location to inspect.

I think to remember that there were games, which used different icons for the different save slots. That would explain the array access - basically implementing said thing.

So, current thesis: The game fails to get these icons into memory (why ever), and then actually fails during saving as expected, as the icon is not there.

**2020-11-11**: DONE via https://github.com/jpd002/Play-/pull/979

The game tries to open the icon file as RW from disc - which fails. Naughty game!

## Mafia startup failure

There seems to be some virtual file system magic going on.

iop_ioman spamms `PreOpen: Error occured while trying to open file : cdrom0:\MAPS\SNOW.IMC;1 : File not found.`

The file indeed does not exist. But there is a `MAPS.DAT` file on disc. Further indication in stdout:

```
MMMMM FreeMem: 23173944
LSI_Init1()-----
lsiOpen: cdrom0:\MAPS.DTA;1
FMM_MAreaConstAlloc - g_pMAreaRBlocks_Begin: 0x20555040 - g_pMArea: 0x20555040
RRRRR qwRBuffMaxUsedSize: 0KB
lsiOpen - ret_error: -1
Is this our CD?
trying to read our CD... - ret: 1
YES.
Is this our CD?
trying to read our CD... - ret: 1
YES.
(last 4 lines repeated over and over)
```

**2020-07-13:** Fixed, but not PR'd yet (see mafia issues at the top). The game expect a more specific error code when trying to open a file which does not exist. Otherwise it assumes a read error, and retries endlessly (see above).

**2020-11-11:** DONE via https://github.com/jpd002/Play-/pull/976

## Missing AFAIL impl. in OpenGL

**Full Metal Alchemist, Lego Star Wars, Suikoden, etc.**

**FIXED:** https://github.com/jpd002/Play-/pull/895

## Junk buffer 2 (DBZ Budokai 1)

**FIXED:** https://github.com/jpd002/Play-/pull/898

There is a noise-texture displayed in the background. Frame debugger revealed that the texture is filled with junk. The texture is filled via path 2 tho, so its definitely not expected.

![](https://user-images.githubusercontent.com/1338408/80923126-d6aa3d00-8d81-11ea-8b5b-02232e57c04f.png)

**2020-05-03:**

Its actually an `LocalToLocal` transfer, which copies stuff from a frame buffer into a texture location. The current implementation of Play only assumes framebuffer 2 framebuffer transfers.

## Burnout 3 startup failure

**FIXED:** https://github.com/jpd002/Play-/compare/9d1d1e4...d96d578

SPU interrupt issue. See DobieStation for fix.

**2020-05-03:**
Zer0xFF made some progress with some thread hacking. Game now loads the intro cinematic, then hangs. Since there is no audio during the intro - SPU theory still holds. 

## Final Fantasy X startup failure

No clue yet.

**FIXED:** Bad rip - does not start even on console.

## Gran Turismo 4 (PAL)

Black screen after "SCEE presents". Still rendering 60 fps tho.

**2020-05-03:**

Not a crash, in fact the language selector and subsequent menus(?) do not render.

ALL XYZF2 calls point to 0,0 - so nothing is ever actually drawn.

Data is provided by path 2, and seems fine. Masking is fine, too.

**2020-05-16:** 

Root cause is a VU issue. The menus not rendering was a regression, which pointed Jean in the right direction.

It was fixed [with some clamping](https://github.com/jpd002/Play-/commit/05106f771f6b864bfa43c64d698992d894315c41), but Jean says its not the right fix (only treating the symptom, not the cause).

**2020-07-13:**

Fixed by now, Jean found the culprit in VU JIT code.