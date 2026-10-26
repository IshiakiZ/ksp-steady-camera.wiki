# How it works

## The wobble

Asked for on 2026-10-13: "A stable camera, because when your ship is rotating really, really fast, the camera shakes a bunch,
and it's kind of unsettling."

What was found in the game's own camera (`FlightCamera.LateUpdate`): after it has put the camera where it belongs, it turns
it once more, every frame, by an angle as large as the craft's spin (in radians a second) times a setting
(`FLT_CAMERA_WOBBLE` in the game's `settings.cfg`, 0.1 as the game comes: a degree for a spin of ten radians a second), about
the spin's own axis as the camera sees it. It is meant as a little life in the picture; in a fast spin the angle is large,
its axis swings round with the craft and jumps with every bump of the physics, and the view shakes.

The mod holds that turn to a share of the game's (none as installed), every frame: the game sets it back from its settings
whenever the camera changes what it follows. The game's settings file is not touched: switched off, the camera is the
game's own again, wobble and all.

## The game's own shake (since 0.2.0)

Besides the wobble, the game shakes its cameras itself (its `CameraFX`): every running engine adds a rumble by its kind (a
solid booster's the strongest, a jet's the least), and the air adds its buffeting at speed. Each frame, as the game places
its outside camera (`FlightCamera.UpdateCameraTransform`, in its LateUpdate), it moves it by the shake (times
`CAMERA_FX_EXTERNAL` in its `settings.cfg`) and turns it by a little of it (0.06 times that); the cockpit camera
(`InternalCamera.UpdateState`, in its Update) by a hundredth and a tenth of it (times `CAMERA_FX_INTERNAL`), which sways the
cockpit view against its instruments. Both settings are 1 as the game comes. Under the test rocket's two solid boosters
the cockpit view swayed some 12 pixels up and down, about once a second, in a picture 1280 wide (found on 2026-10-19 while
looking at the cockpit view at high g).

`Engines' shake kept` and `In the cockpit` hold each to a share of the game's (1 as the game has it, as installed; 0 none).
The share is set at the very start of each frame, before either camera moves, and the game's own values are given back
once both have (the last of the frame's late stages). The game's settings never keep it: it is not set while the game's
pause menu is open (where its settings are changed); if they are changed while it is set, the game's new ones stand; and if
the game writes its settings file while the share is set (some of its windows do, on a click), the file is written again
with its own values the same frame. Measured (2026-10-19, the test rocket under its two solid boosters, each view filmed
two seconds at thirty frames a second, how far the picture moved worked out frame by frame): in the cockpit view, as the
game has it, the instruments wandered 12 px across and 13 px up and down in a picture 1280 wide, jittering 1.7 px from
one frame to the next; with none of it kept, 0.5 px and still. Outside, at the game's own distance, its shake is slight:
a jitter of 0.5 px across against 0.2 with none kept. The game's settings file said 1 and 1 before and after.

## Gliding to what it follows next

When the camera begins to follow something else (a kerbal stepping out, another craft near by taken over, a part aimed at
with the game's "aim camera"), the game puts the camera's pivot on its new target at once (`FlightCamera.SetTarget`), and the
picture jumps by however far the camera moved. With "Glide to what it follows next" on, the camera is drawn from where it
was and glides to its new place over 0.6 s (not over more than 150 m: further, it still goes at once). It is moved only while
each frame is drawn, and put back after, so the game's own camera never sees an offset (the first try moved the pivot itself,
and when a kerbal stepped out it put the camera under the launch pad: a kerbal's pivot is his own, and nothing set it back).

Where the game also turns the view at the switch (a kerbal going out or coming back aboard, another craft taken over), the turn
is eased out over the same 0.6 s. Until 2026-10-24 only the place was: the picture turned at once and then slid across from the
old place, the craft out of sight for half a second, which looked worse than the game's own cut. The two cameras that take the
flight camera's look before it is glided, the stars' and the far scene's in scaled space, are turned with it while each draws,
so the Mun, the sun's disc and the far ground turn with the rest.

**At a docking's latch** (since 0.3.0) the camera follows the same thing, but as the two craft join the game sets its camera's
heading and pitch afresh against a frame of its own that it then eases round, and the view leapt round the craft from one frame
to the next (85 degrees in the dockings filmed on 2026-10-25, the AI Bridge's docking program's and by hand alike; given back the
old angles, the camera went on round with the frame). Now the camera is kept where it was from the craft: drawn from there on
the latch's frame, and for a second and a half after the game's angles are made again from that place by the game's own
`SetCamCoordsFromPosition`, the camera drawn from there until the game's own placing has come back to it (two frames), the
stars' and the far scene's cameras turned with it. Filmed with every frame: no flash or jump at the latch. Only while the game
itself is placing its camera: a camera another mod holds (Cinema Camera's moves) is left alone.

**Mended in 0.3.1:** on the PC (Direct3D 11), and here too with the other craft left turning, one frame of
another view still showed at the latch (the motion tool's flash: 100 % of the picture there, 59 % here), and the next frame
was smeared with it (Scatterer's temporal anti-aliasing carries each frame into the next). The camera had been put back where
it was, and then the game's `SetCamCoordsFromPosition` called, which ends by turning the camera's pivot: the camera hangs
from the pivot, so it was swung off again and drawn from there. Now it is put back after that call, its place and its turn,
and the cameras of the stars and the far scene are turned from the look they took from the game's camera that frame (the far
scene's camera takes it at its order 550 and the stars' at 1000, after the game's camera at 30 and before this mod's late
step at 8008). Filmed again with every frame, the other craft left turning and held still by its SAS: no flash or jump at
the latch; and on the PC on Direct3D 11 (its docking test, the other craft left turning): docked, no flash at the latch.

(The game's camera already eases its pivot towards the craft's centre of mass over a second or two when that moves, as at
staging, when the spent stage falls away: there is no jump there to glide over. Nor does a craft standing on the ground
tremble in the picture, as the physics of legs and wheels might make it: looked at on 2026-10-19, the lander standing on the
Mun and the test rocket on the pad, filmed two seconds each from 15 m, moved 0.1 px at most, the camera's pivot still against
their centres of mass.)

## With Smooth Running

Smooth Running's "each frame at its own moment" carries every craft and the camera with it to where they have got to when
the frame is drawn. Looked at together (2026-10-18): in the locked view at 229 degrees a second the world's judder fell from
0.35 to 0.07-0.08 with it; the chase view, which follows the way the craft goes and not the way it points, is carried
without turning. Through changes of time warp and at a low frame rate (2026-10-19, in orbit, the Docking Test, looking
down past it at the planet): the ground's judder held at 20 frames a second 0.32 with Steady Camera and 0.32 without, and
through 30 s of warp and back 0.81 with it and 0.88 without: it neither adds to it nor takes from it.
