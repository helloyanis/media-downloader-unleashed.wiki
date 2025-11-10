# Troubleshooting

## ❓️ The add-on doesn't detect my media!

> 💡 Make sure you followed the procedure in the [step by step usage guide](Start using the add-on.md) and that you are NOT trying to download a YouTube video. YouTube uses their own streaming system which they change regularly, and I recommend using [yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#readme) for that.

## ❓️ The add-on detected things but there are too many items in the list!

> 💡 Usually, the first item that was detected (at the top of the list) is the one you want to download. On Firefox, you can also check which website made the request to help you find the one you want.

## ❓️ The `Preview media` button opens a blank page!

> 💡 This is a known issue. It happens with some websites where the stream can't be previewed due to an incompatibility with the library I use to load previews of live streams, but you should still be able to download it.

## ❓️ Two files were downloaded, one with only audio and one with only video!

> 💡 The website you downloaded from separates its audio and video streams so both got downloaded. You can merge them into a single video file with audio by using [ffmpeg](https://ffmpeg.org/) with the following command in the folder with the two files :

```ps1
ffmpeg -i $filename_video.ts -i $filename_audio.mp3 -c copy $filename.mp4
```
*Make sure to replace `$filename` with the actual names of the audio and video files*

## ❓️ A zip file was downloaded! How do I play it?

> 💡 You downloaded an MPEG-Dash stream (MPD). To play it, extract it and play the `.mpd` file using [VLC Media Player](https://www.videolan.org/vlc/), or another compatible player. If the file does not play, make sure `Fix MPD files` was **enabled** in the add-on's settings tab when downloading the file.

## ❓️ A 0 second / empty media file was downloaded! - The media is corrupted!

> 💡 Retry downloading the file. If the issue occurs again, open a new issue or send me an email (using the button in the add-on's settings tab) including :
> - The link to the website with the video
> - The platform and browser you use (Android or Windows, & Firefox or Chrome for example)
> - The video player you use
>
> I will then try to see what's going on!