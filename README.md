# Put the video files here

The Academy home expects three files in this folder, named exactly:

| File | What it is | Required |
| --- | --- | --- |
| `welcome.mp4` | the welcome video, H.264 MP4, 1920x1080 | yes |
| `welcome.vtt` | the captions | yes |
| `welcome-poster.jpg` | the still shown before anyone presses play, 1920x1080 | optional but recommended |

## Uploading to Canvas Files

Keep the folder structure. In Canvas Files the Academy lives at:

```
cepi-academy/
  web/
    academy-home.html
    media/
      welcome.mp4
      welcome.vtt
      welcome-poster.jpg
    practice/
      headings-practice.html
      prompt-builder.html
```

The page refers to the video as `media/welcome.mp4`, a path relative to the HTML file, so as long as `media` sits beside `academy-home.html` it will play. Publish the folder and every file inside it, or faculty will see a blank player.

## About the captions

`welcome.vtt` already carries the approved script. **The timings are estimates.** Play the video with the captions on and adjust the numbers until they match. The format is `start --> end`, in hours:minutes:seconds.milliseconds.

If your recording tool exports its own VTT or SRT, use that instead and rename it to `welcome.vtt`. For SRT, save it as VTT by adding the line `WEBVTT` at the very top.

Never burn captions into the video itself. They can't be corrected, can't be turned off, and screen readers can't reach them.

## Making the poster image

Take a frame where you look settled rather than mid-word, export it at 1920x1080, and save it as `welcome-poster.jpg`. Without it, the player shows a black rectangle until it loads.

## File size

Keep the MP4 under about 50 MB. A one-minute 1080p video at a sensible bitrate lands around 15 to 30 MB. Anything much larger is slow for faculty on a phone.
