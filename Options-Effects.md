# Effect Options

* `effects.glare`: Whether to add glare when a key is pressed. Greatly increases render time.
* `effects.glare_size`: [x, y] pixel size of glare.

* `effects.dots`: Whether to add small dots that move upward when a key is pressed.
* `effects.dots.style`: The style of the dots. Options are below:
    * `FLOATING`: The dots gently float upward and disappear.
    * `BOUNCING`: The dots shoot upwards and bounce on the piano.
    * `SPARKS`: The dots shoot out of the keys with a great speed and disappear quickly.
* `effects.dots.dps`: Number of dots per second per note to generate.
* `effects.dots.lifetime`: Lifetime (frames) of each dot. Will be varied slightly each dot randomly.
