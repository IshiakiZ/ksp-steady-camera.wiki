# Settings

In the Keystone window (the keystone button on the game's toolbar, or Alt-K; Option-K on a Mac), under **Steady Camera**:

* **Steady camera** (on): off, the camera is the game's own again, with its wobble.
* **Wobble kept** (0): how much of the game's own wobble with the craft's spin is kept: 0 none, 1 all of it, as the game has it.
* **Engines' shake kept** (1): how much of the game's own camera shake (its engines' rumble, a solid booster's most, and the
  air's buffeting) is kept outside the craft: 1 as the game has it, 0 none. (Since 0.2.0.)
* **In the cockpit** (1): the same in the cockpit view, where the game's shake sways the view against the instruments.
  (Since 0.2.0.)
* **Glide to what it follows next** (on): when the camera changes what it follows, it glides there over 0.6 s instead of
  jumping (up to 150 m).

With Keystone 0.11.0 the page has a Simple view (the settings above) and an Advanced one, which adds two finer details
(with an older Keystone they are on the page with the rest). Each as installed is the camera as it was before them:

* **The glide takes** (0.6 s): how long the camera takes to glide to what it follows next, easing in and out, 0.1 to 3 s.
* **Glided no further than** (150 m): from further than this the camera goes to what it follows next at once, as the game
  has it, 10 to 1000 m.

The page also says how fast the craft is spinning, how far the game would have turned the view for it, and how far the last
glide went.
