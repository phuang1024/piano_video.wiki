# Piano Options

* `piano.video_offset`: Seconds. Increase this to make the video come in earlier.
* `piano.video_crop`: List of values for cropping out the piano:
```
{
    "piano.video_crop": [
        [
            [x1, y1],
            [x2, y2],
            [x3, y3],
            [x4, y4]
        ],
        fade_length
}
```
Give (x, y) pairs in clockwise order starting from the top left.
Fade length is the length in pixels to fade to black.

* `piano.height_fac`: Factor multiplier for the height.

* `piano.top`: Style of the top of the piano:
    * `"NONE"`: Don't add anything to the top
    * `"LIGHT_BAR"`: Add a thin bar to the top that lights up when a key is pressed

* `piano.octave_lines`: Whether to draw thin lines for octave separators.