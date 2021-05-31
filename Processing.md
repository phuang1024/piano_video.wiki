# Processing the Files

From your recordings, you should have a minimum of two files: The video file and the MIDI file.

## Useful Tools

* `ffmpeg`, very helpful for both audio and video processing
* `fluidsynth`, best (in my opinion) MIDI synthesizer
* `audacity`, helpful for processing the audio sound

## Audio Processing

1. First, we need to generate the audio from the MIDI file. I like to use fluidsynth along with [this soundfont][sf].
Run this command to generate the audio: `fluidsynth -a alsa -T raw -g 0.7 -F - /PATH/TO/SOUNDFONT.sf2 MIDI.mid | ffmpeg -f s32le -i - -filter:a "volume=2" AUDIO.mp3` (edit capital values to match your files)
2. This is an optional step. Load your audio into Audacity and add the effects you like. I usually add bass boost and reverb.

## Video Processing

1. Make sure your video has your hands coming from the bottom. If you need to rotate it, **ffmpeg will not work** because ffmpeg uses rotation metadata, which Piano Video cannot read. You must re-encode each rotated frame of the video. I usually use [Blender][blender]'s video editor for this.
2. You may optionally compress the video to reduce disk space with this command: `ffmpeg -i ORIGINAL.mp4 -c:v libx265 -c:a mp3 -crf 26 COMPRESSED.mp4`. Again, replace capital words with your preferred names.

[blender]: https://blender.org
[sf]: https://sites.google.com/site/soundfonts4u/#:~:text=Yamaha%20C5%20Grand-v2.3