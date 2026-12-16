# Picture Slideshow Video

Create a video from your pictures with a song only in the background.

## Recommended tools (from GitHub)

### 1. videoshow (simplest)
```bash
npm install videoshow
```
Turns a folder of images + an MP3 into a finished video.

### 2. editly
```bash
npm install -g editly
```
More powerful: transitions, effects, precise audio control.

### 3. FFmpeg slideshow scripts
https://github.com/tanersener/ffmpeg-video-slideshow-scripts

## Quick FFmpeg one-liner
(after renaming your images to img001.jpg, img002.jpg, etc.)
```bash
ffmpeg -framerate 1 -i images/img%03d.jpg -i song.mp3 -c:v libx264 -c:a aac -shortest -pix_fmt yuv420p output.mp4
```

## How to use
1. Put your pictures in an `images/` folder
2. Put the song (MP3) in the root
3. Run one of the tools above
4. Done — song plays only in the background of the picture video

Created for quick Amy Shark / personal photo video projects.
