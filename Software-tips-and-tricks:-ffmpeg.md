[ffmpeg documentation](https://ffmpeg.org/ffmpeg.html)

### To find info about a video
    ffprobe file.extension
This provides framerate, bitrate, image size, and a lot more.

# Conversions 
### To convert between video file formats
    ffmpeg -i input.webm output.mp4
There are a million ways to customize the default settings that come with each video file format, but this is the starting point.
### To turn a video into a series of images
    ffmpeg -i input.mp4 frame%04d.png
- Pick your favorite image format – most common ones are supported.
- `%04d` is substituted with a 4-digit zero-padded number that increments for each output image.
### To turn a series of images into a video
    ffmpeg -r 30 -i frames/frame%04d.png -pix_fmt yuv420p output.mp4 
- Change `frame%04d.png` if needed to match the format of your frames’ filenames. `%04d` means 4-digit zero-padded number.
- `-r` is the fps. `-framerate` also apparently works. Internet says these must go before the `-i` to specify the input framerate (?).
- `-pix_fmt yuv420p` is needed to get QuickTime to be able to open the video. The default without that is yuv444p which QuickTime currently can't open.

If you’re making a gif, do the following, otherwise quality is usually shit ([source](https://engineering.giphy.com/how-to-make-gifs-with-ffmpeg/)):

    ffmpeg -i frames/frame%02d.png -filter_complex "[0:v] palettegen" palette.png
    ffmpeg -i frames/frame%02d.png -i palette.png -filter_complex "[0:v][1:v] paletteuse" output.gif

### To set bitrate to a given value
This is an easy way to reduce the filesize of a large video, usually only sacrificing a small amount of quality if you chose an appropriate bitrate.

    ffmpeg -i input.mp4 -b 5M output.mp4
`5M` specifies to compress to get a target bitrate of 5Mbps. The true bitrate produced by this sort of command is not always exactly the target, so use `ffprobe output.mp4` to check the bitrate you got.

# Misc common operations

### To drop frames to achieve a lower framerate

    ffmpeg -i input.mp4 -r 20 output.mp4

- `-r` gives the new framerate

### To cut/crop a particular time range out of a longer video [(source)](https://stackoverflow.com/questions/18444194/cutting-the-videos-based-on-start-and-end-time-using-ffmpeg)
    ffmpeg -i input.mp4 -ss 00:01:00.05 -to 00:02:00 output.mp4
- `-ss` gives start time (`hh:mm:ss.ss` -> hour, minute, second and fraction of a second)
- `-to` gives end time
- You can add `-c copy` to the command to make it go very fast (skip re-encoding) but then it has some issues (like a few black frames at the start) if your start point wasn’t right on a keyframe.

### To remove an audio track from a video+audio file
Add `-an` to the command before the output name

    ffmpeg -i input.mp4 -an output.mp4

# Filters: commands that actually manipulate the contents of the video:
[Filters documentation](https://ffmpeg.org/ffmpeg-filters.html).

If you just want to use single filters to do simple manipulations, you can use the `-vf` syntax (one input, one output). If you want do unlock the full power of ffmpeg, you'll want to use `-filter_complex` operations (any number of inputs, any number of outputs). Below I provide examples of both.

## Some `-vf` examples

### To speed up or slow down the playback
See [setpts ("set presentation timestamp") documentation](https://ffmpeg.org/ffmpeg-filters.html#setpts_002c-asetpts)

    ffmpeg -i input.mp4 -vf 'setpts=0.1*PTS' output.mp4

- `setpts=0.1*PTS` provides a 10x speedup
- `setpts=0.5*PTS` provides a 2x speedup
- `setpts=2*PTS` provides a 2x slowdown


### To crop a video’s width and/or height ([source](https://video.stackexchange.com/questions/4563/how-can-i-crop-a-video-with-ffmpeg))
    ffmpeg -i input.mp4 -vf "crop=in_w-1600:in_h-100" output.mp4

The command above crops off equal amounts on the right and left, and on the top and bottom, but you can specify where you want the crop to be with:
    ffmpeg -i input.mp4 -vf "crop=width:height:xstart:ystart" output.mp4

### To rescale a video to a certain width/height
SUPER helpful tutorial with more options and details at https://trac.ffmpeg.org/wiki/Scaling

    ffmpeg -i input.mp4 -vf scale=320:-2 output.mp4

The `-2` means auto set the height to a multiple of 2 that’s closest to maintaining the aspect ratio given a width of 320. Can also do -1 to allow any height, but some encoders (most notably the default `.mp4` encoder) need even heights.

### To rotate a video ([source](https://www.ostechnix.com/how-to-rotate-videos-using-ffmpeg-from-commandline/))
    ffmpeg -i input.mp4 -vf "transpose=1" output.mp4

- `transpose=0`: Rotate by 90 degrees counter-clockwise and flip vertically. This is the default.
- `transpose=1`: Rotate by 90 degrees clockwise.
- `transpose=2`: Rotate by 90 degrees counter-clockwise.
- `transpose=3`: Rotate by 90 degrees clockwise and flip vertically.
- Use `transpose=1,transpose=1` to flip 180 degrees.

### To flip a video
    -vf hflip
    -vf vflip

### To loop a video ([source](https://superuser.com/questions/1089525/how-to-loop-a-video-back-and-forth-with-ffmpeg/1089614))
    ffmpeg -i input.mp4 -vf "loop=1:300" output.mp4
Could also use a setpts argument here?
The `1` specifies how many loops to add. So if this is `n`, there will be `n+1` copies of the input video in the output video. The `300` is something about how many frames from the original video should be copied, so set it to the number of frames in the original video to copy the whole thing. Behavior seems bad if it’s set to a value lower than the full video frame count.

### To put a text overlay on a video ([source](https://stackoverflow.com/questions/17623676/text-on-video-ffmpeg/17624103))

    ffmpeg -i input.mp4 -vf drawtext="text='Motor neurons': fontcolor=black: fontsize=128: x=(w-text_w)/2: y=(h-text_h)/2" output.mp4 
    ffmpeg -i input.mp4 -vf drawtext="text='Motor neurons': fontcolor=black: fontsize=128: x=250: y=130: box=1: boxcolor=black@0.1: boxborderw=30",drawtext="text='Sensory neurons': fontcolor=black: fontsize=128: x=1550: y=120: box=1: boxcolor=black@0.1: boxborderw=15"

You can put newlines in the middle of the `text=‘blah’` commands to actually put newlines into the labels. To do this, the command has to be put into a `.sh` file and then run, since you can’t enter newlines in a terminal line without it running the command. (Well there's probably a way, I just haven't bothered to figure it out.) Like so – notice the lines that don’t have a \ at the end of them:
```
ffmpeg -i T1bCS+2714\(81A07\)+9207\(35C09\).mp4 -vf \
drawtext="text='EM motor neuron
most similar to 81A07': tabsize=5: fontcolor=black: fontsize=96: x=40: y=40: box=1: boxcolor=#05ff00: boxborderw=20",\
drawtext="text='EM motor neuron
most similar to 35C09': fontcolor=black: fontsize=96: x=40: y=240: box=1: boxcolor=#d322ff: boxborderw=20",\
drawtext="text='left T1 bCS neurons': fontcolor=white: fontsize=96: x=40: y=440: box=1: boxcolor=#a2142f: boxborderw=20",\
drawtext="text='right T1 bCS neurons': fontcolor=white: fontsize=96: x=40: y=570: box=1: boxcolor=#0072bd: boxborderw=20",\
drawtext="text='bCS -> 81A07 synapse': fontcolor=red: fontsize=96: x=135: y=700" \
T1bCS+2714\(81A07\)+9207\(35C09\)_labeled_nosynapse.mp4
```

### To get rid of a rotation flag in a video’s metadata, which seems to happen with some zoom video recordings ([source](https://stackoverflow.com/a/22802402/18086438))
    ffmpeg -i input.mp4 -c copy -metadata:s:v:0 rotate=0 output.mp4

Because this is a -c copy command it finishes basically instantly even for ~GB sized files since it doesn’t have to decode and re-encode the video.

## Some `-filter_complex` examples
`-filter_complex` functions can process multiple streams (which can either be multiple input files, or different processing streams of a single input file). Understanding how to put together sequences of filters is fundamental if you want to do anything complex, so you may want to read [this section of the documentation](https://ffmpeg.org/ffmpeg-filters.html#Filtering-Introduction).

### To horizontally/vertically concatenate (put side-by-side/above-and-below) two videos or images
    ffmpeg -i vid1.mp4 -i vid2.mp4 -filter_complex hstack vid1-vid2-side-by-side.mp4
    ffmpeg -i vid1.mp4 -i vid2.mp4 -filter_complex hstack vid1-vid2-vertically-stacked.mp4

More explicitly, the hstack filter command above is equivalent to `-filter_complex [0][1]hstack[output]`, but `hstack` and `vstack` expect two inputs and provide one output, so stream identifiers (`[0]`, `[1]`, and `[output]`) don't need to be specified. 

### To insert an image on top of a video at a particular location
    ffmpeg -i inputVideo.mp4 -i inputImage.png -filter_complex "[0:v][1:v] overlay=40:690" outputVideo.mp4

It matters that the `-i video` comes first and the `-i image` comes second, given this order of [0:v][1:v]. (The `:v` might not be necessary, can just do [0] and [1]?)

### To bounce a video (concatenate it with a play-in-reverse version of the video) ([source](https://superuser.com/questions/1089525/how-to-loop-a-video-back-and-forth-with-ffmpeg/1089614))
    ffmpeg -i input.mp4 -filter_complex "[0]reverse[r];[0][r]concat,setpts=N/30/TB" output.mp4

The `30` needs to be replaced with the frame rate of the video. The `setpts` thing seems to me to be optional and unrelated to the reverse concatenation – instead “setpts is applied to avoid frame drops” according to the source.

### More examples of putting some filters together into a `filter_complex` chain
Crop the x axis down by a bit on 3 separate input videos, then put them all side by side

    ffmpeg -i "$in1" -i "$in2" -i "$in3" -filter_complex "[0]crop=in_w-200:in_h[c0]; [1]crop=in_w-200:in_h[c1]; [2]crop=in_w-300:in_h[c2]; [c0][c1]hstack[h1]; [h1][c2]hstack" tmp.mp4 

Take a video and make a new one that plays its second half, then its second half reversed, then its first half reversed, then its first half forward. (Also convert webm to mp4.) (Note that `half_frames` is a variable I defined in the terminal before running this command.)

    ffmpeg -i "$i" -filter_complex "[0]split[start][end]; [start]trim=end_frame=$half_frames, split[start_fwd][start_rev]; [start_rev] reverse [start_rev]; [end] trim=start_frame=$half_frames, setpts=PTS-STARTPTS, split [end_fwd][end_rev]; [end_rev] reverse [end_rev]; [end_fwd][end_rev][start_rev][start_fwd]concat=n=4" "${i/.webm/.mp4}"

# Other
To convert a `.heic` image (a format for iPhone photos) to `.jpg` or any other format, don’t use ffmpeg because it doesn’t support heic yet, instead use the mac-native program sips ([source](https://apple.stackexchange.com/a/410920))

    sips -s format jpeg myfile.heic --out myfile.jpg

# Video encoders
### [H.264 aka "AVC"](https://en.wikipedia.org/wiki/Advanced_Video_Coding) (older)
- [FFMPEG page for H.264 encoding](https://trac.ffmpeg.org/wiki/Encode/H.264)
- Use `-c:v libx264` to specify you want to encode has H.264.
- The CRF (constant rate factor) determines quality. "23 is the default. ... A lower value generally leads to higher quality, and a subjectively sane range is 17–28. Consider 17 or 18 to be visually lossless or nearly so; it should look the same or nearly the same as the input but it isn't technically lossless. The range is exponential, so increasing the CRF value +6 results in roughly half the bitrate / file size, while -6 leads to roughly twice the bitrate." Set this with `-crf $num`.
- Read the FFMPEG page for more customizability.

### [H.265 aka "HEVC"](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) (newer)
- [FFMPEG page for H.265 encoding](https://trac.ffmpeg.org/wiki/Encode/H.265). "25–50% bitrate savings compared to H.264 video encoded with libx264, while retaining the same visual quality."
- Use `-c:v libx265 -tag:v hvc1` to specify you want to encode as H.265, and add a tag that allows H.265 videos to be opened by Macs without complaints.
- `-crf $num` is again an important option here, but this time "The default is 28, and it should visually correspond to libx264 video at CRF 23, but result in about half the file size."

# Investigating Apple/Dropbox's video format choice
When I take videos on my iPhone and then have Dropbox upload them, they end up as `.mov` files with this video format:
```
> ffprobe iphone-dropbox-video.mov
...
    Stream #0:0(und): Video: hevc (Main 10) (hvc1 / 0x31637668), yuv420p10le(tv, bt2020nc/bt2020/arib-std-b67), 1920x1080, 3349 kb/s, 29.87 fps, 30 tbr, 600 tbn, 600 tbc (default)
    Metadata:
      rotate          : 90
      creation_time   : 2023-02-16T08:42:03.000000Z
      handler_name    : Core Media Video
      encoder         : HEVC
...
```
(I'm not sure if this format results from choices made by Apple or by Dropbox – I might try to figure that out at some point.)

If I try to do something simple like `ffmpeg -i iphone-dropbox-video.mov iphone-dropbox-video.ffmpeg.mov`, the colors look like shit – see original video on left and ffmpeg output on right:  
![Screen Shot 2023-02-16 at 10 25 54 AM](https://user-images.githubusercontent.com/23616964/219324714-1ecb526e-767e-4abf-98ed-276dcdd31089.png) ![Screen Shot 2023-02-16 at 10 25 56 AM](https://user-images.githubusercontent.com/23616964/219324754-e2a7579e-6cf2-43a1-9c6f-ba69fbca5142.png)  
The output video has
```
> ffprobe iphone-dropbox-video.ffmpeg.mov
...
    Stream #0:0: Video: h264 (High 10) (avc1 / 0x31637661), yuv420p10le, 1080x1920, 1211 kb/s, 30 fps, 30 tbr, 15360 tbn, 60 tbc (default)
    Metadata:
      handler_name    : Core Media Video
      encoder         : Lavc58.91.100 libx264
...
```
Clearly a number of things are different, but not all these differences are related to color. From a bunch of googling and testing, it looks like the `bt2020nc/bt2020/arib-std-b67` part of the original video is the part related to color, and I can keep that by adding `-colorspace bt2020nc -color_primaries bt2020 -color_trc arib-std-b67` to my ffmpeg command, like so:

    ffmpeg -i iphone-dropbox-video.mov -colorspace bt2020nc -color_primaries bt2020 -color_trc arib-std-b67 iphone-dropbox-video.ffmpeg.mov

This properly gives me the `yuv420p10le(tv, bt2020nc/bt2020/arib-std-b67)` line when I `ffprobe` this output video, and the output video indeed looks very similar to the input video. However the output is encoded with H.264, whereas I want to keep H.265 to match the original apple/dropbox video. Following the section above on video encoders, and choosing to keep higher-than-default image quality via `-crf 20`:

    ffmpeg -i iphone-dropbox-video.mov -c:v libx265 -tag:v hvc1 -crf 20 -colorspace bt2020nc -color_primaries bt2020 -color_trc arib-std-b67 iphone-dropbox-video.ffmpeg.mov

The resulting video is visually indistinguishable from the original iphone-dropbox video but about 3x smaller file size for the one video I've tried this on so far. Hurray.
**Update (October 2026):** The format comes from Apple, not Dropbox: iPhones record "HDR Video" as 10-bit HEVC in the HLG format (`arib-std-b67`), and Dropbox just uploads the original file. The color tags getting dropped was a limitation of the old ffmpeg used above (version 4.3, `Lavc58`). ffmpeg 5 and newer carry the input's color tags (and its 10-bit pixel format) over to the output automatically, so the `-colorspace`/`-color_primaries`/`-color_trc` options are no longer needed, and hardcoding them is harmful because it mislabels standard (non-HDR) videos as HDR. Also note that in ffmpeg 9, `-color_primaries` and `-color_trc` given as output options are ignored. To deliberately relabel colors, use a filter instead, e.g. `-vf setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709`.
