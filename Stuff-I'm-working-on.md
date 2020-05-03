# Rendering junk

## Missing AFAIL impl. in OpenGL

**Full Metal Alchemist, Lego Star Wars, Suikoden, etc.**

https://github.com/jpd002/Play-/pull/895

## Pixel offset madness

**Lego Star Wars, Suikoden, Ring of Red, etc.**

https://github.com/jpd002/Play-/pull/897

## Junk buffer 1 (Lego Star Wars)

Strange, black overlay in the background. Debug mode reveals its using a PSMZ24 format for a pixel buffer. DBZ Budokai Tenkaichi 2 does, too - but with no visual impact (as opposed to Lego Star Wars).

## Junk buffer 2 (DBZ Budokai 1)

There is a noise-texture displayed in the background. Frame debugger revealed that the texture is filled with junk. The texture is filled via path 2 tho, so its definitely not expected.

# Startup failures

## Burnout 3

SPU interrupt issue. See DobieStation for fix.

## Final Fantasy X

No clue yet.

## Star Wars The force unleashed

Sends garbage Sif RPC, which trips asserts in debug mode. Without debug mode, it is stuck after the RPC. Correlation?

## Star Wars Racer Revenge

Stuck after Lucas Arts logo. Did work (get into menu) at some time with Play.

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