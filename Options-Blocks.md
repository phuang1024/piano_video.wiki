# Block Options

* `blocks.time_offset`: Time (seconds) that blocks should come in early. If the blocks are hitting the keys late, increase this value.
* `blocks.time_mult`: Time multiplier of blocks. If the blocks are aligned in the beginning but come in early at the end, set this value to a tiny bit below zero (about 0.997).
* `blocks.x_offset`: X position offset of blocks. Increase to move blocks right, and decrease to move them left.
* `blocks.black_width_fac`: Black key width factor of white keys.
* `blocks.speed`: Speed in screens per second.
* `blocks.stabilize_fast`: Whether to stabilize fast notes (make fast notes the same length)
* `blocks.stabilize_max_time`: Max time in frames to stabilize a note. If a note has a duration less than this value, it will be stabilized.
* `blocks.stabilize_new_time`: The new duration in frames after a block is stabilized.

* `blocks.style`: Style of blocks.
    * `PREVIEW`: Renders blocks as white rectangles. Meant for a fast preview render.
    * `SOLID`: Renders blocks as rounded and solid rectangles.
* `blocks.rounding`: Rounding radius in pixels of blocks.
* `blocks.fade_top`: Whether dim the pixels near the top. (TODO)
* `blocks.color`: [R, G, B] color of blocks.
* `blocks.glow`: Whether to add a glow around the block. Somewhat increases render time.
* `blocks.glow_color`: [R, G, B] color of glow.
* `blocks.border`: Border width (pixels) of blocks. Doesn't work yet.
* `blocks.border_color`: [R, G, B] color of block border. Doesn't work yet.
