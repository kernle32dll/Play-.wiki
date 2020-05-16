# Rendering junk

## Missing AFAIL impl. in OpenGL

**Full Metal Alchemist, Lego Star Wars, Suikoden, etc.**

**FIXED:** https://github.com/jpd002/Play-/pull/895

## Pixel offset madness

**Lego Star Wars, Suikoden, Ring of Red, etc.**

**PARTIALLY FIXED:** https://github.com/jpd002/Play-/pull/897

![](https://user-images.githubusercontent.com/1338408/80894736-115a9980-8cde-11ea-9eac-5131eda688f1.png)
![](https://user-images.githubusercontent.com/1338408/80894769-7f06c580-8cde-11ea-9854-866d48e793a0.png)
![](https://user-images.githubusercontent.com/1338408/80894819-00f6ee80-8cdf-11ea-8ba6-829e5c814ff5.png)

## Junk buffer 1 (Lego Star Wars)

Strange, black overlay in the background. Debug mode reveals its using a PSMZ24 format for a pixel buffer. DBZ Budokai Tenkaichi 2 does, too - but with no visual impact (as opposed to Lego Star Wars).

![](https://user-images.githubusercontent.com/1338408/80894770-8037f280-8cde-11ea-8c96-66b80a11f54d.png)

## Junk buffer 2 (DBZ Budokai 1)

**FIXED:** https://github.com/jpd002/Play-/pull/898

There is a noise-texture displayed in the background. Frame debugger revealed that the texture is filled with junk. The texture is filled via path 2 tho, so its definitely not expected.

![](https://user-images.githubusercontent.com/1338408/80923126-d6aa3d00-8d81-11ea-8b5b-02232e57c04f.png)

**2020-05-03:**

Its actually an `LocalToLocal` transfer, which copies stuff from a frame buffer into a texture location. The current implementation of Play only assumes framebuffer 2 framebuffer transfers.

## Reading CLUT from framebuffer (DBZ Budokai Tenkaichi 2)

This game does something nifty. It renders something to a framebuffer, and then uses that as a CLUT texture for rendering the character models.

Problem is, the data written to the framebuffer never propagates back to Play's memory, and as such is unavailable when the CLUT information is required.

I suspect we need a mechanism to write back the framebuffer to its bufPtr in Play's memory. But how and when are left to figure out. Maybe some `glReadPixels` magic?

![](https://user-images.githubusercontent.com/1338408/80925096-70c3b280-8d8d-11ea-8c00-8aca49a6edce.png)

## Black-overlay (DBZ Budokai 1 story intro)

There is a short scene in the DBZ Budokai intro (in-game, not the intro before the title screen), where all non-character models are rendered way to dark.

The issue is that there is a black overlay being renderer over the scene, before rendering the character models. Judging by the frame debugger, Play! is - for all intents and purposes - rendering correctly. But its obviously not correct, so something is wrong.

Since the black overlay has a huge Z value, I presume some kind of depth test failure. But the depth test in that case is set to always pass (hence its drawn on top).

![](https://user-images.githubusercontent.com/1338408/80925095-6f928580-8d8d-11ea-8993-9f451c4f366f.png)

**2020-05-04**: 
bobert was able to narrow it down: https://github.com/jpd002/Play-/compare/f09c4d5...5ee061a

# Other stuff

## Audio de-sync (DBZ Budokai 1)

Might be a PAL-only issue (50 vs 60 hz), but the audio during any cinematic de-syncs pretty quickly.

Its hard to tell by [literalmente-game's compat report](https://github.com/jpd002/Play-Compatibility/issues/660), but audio does seem to not de-sync for him. And he is testing the NTSC release.

**2020-05-03:**

Confirmed to be a PAL-only issue.

# Startup failures

## Burnout 3

**FIXED:** https://github.com/jpd002/Play-/compare/9d1d1e4...d96d578

SPU interrupt issue. See DobieStation for fix.

**2020-05-03:**
Zer0xFF made some progress with some thread hacking. Game now loads the intro cinematic, then hangs. Since there is no audio during the intro - SPU theory still holds. 

## Final Fantasy X

No clue yet.

**FIXED:** Bad rip - does not start even on console.

## Star Wars The force unleashed

Sends garbage Sif RPC, which trips asserts in debug mode. Without debug mode, it is stuck after the RPC. Correlation?

## Star Wars Racer Revenge

Stuck after Lucas Arts logo. Did work (get into menu) at some time with Play.

## God of war (PAL)

Without debug mode: Reaches menu (with polygon explosions), but hard crashes Play! when trying to start a game.

![](https://user-images.githubusercontent.com/1338408/80962276-0bafa180-8e0d-11ea-95e6-b270fc58bcaf.png)

With debug mode: Trips an assert due to a faulty VIF command (also trips several Mc2 related asserts beforehand, too). Dobie does not moan (there is a die for invalid commands), so I presume there is some logic error in the VIF unpacking logic.

## Gran Turismo 4 (PAL)

Black screen after "SCEE presents". Still rendering 60 fps tho.

**2020-05-03:**

Not a crash, in fact the language selector and subsequent menus(?) do not render.

ALL XYZF2 calls point to 0,0 - so nothing is ever actually drawn.

Data is provided by path 2, and seems fine. Masking is fine, too.

**2020-05-16:** 

Root cause is a VU issue. The menus not rendering was a regression, which pointed Jean in the right direction.

It was fixed [with some clamping](https://github.com/jpd002/Play-/commit/05106f771f6b864bfa43c64d698992d894315c41), but Jean says its not the right fix (only treating the symptom, not the cause).

## Mafia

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