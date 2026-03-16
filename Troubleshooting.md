# Troubleshooting

## ❓️ The download failed with an error!

| **Error name** | **Possible causes** | **Solution** |
|---|---|---|
| `NetworkError when attempting to fetch resource.` | <ul><li>Poor internet connection (or no connection at all)</li><li>Your firewall blocks the website</li></ul> | <ul><li>Check the strength of your internet connection and try again</li><li>Check your network and firewall settings</li></ul> *When the `Media Cache` option is enabled and this error occurs mid-download, starting the download again should skip downloading the parts that were already downloaded* |
| `Content-Length header of network response exceeds response Body.`<br>`Error reading response stream: Error in input stream` | <ul><li>The download started correctly but your internet connection stopped working in the middle of a request</li></ul> | <ul><li>Check the strength of your internet connection and try again</li></ul> *When the `Media Cache` option is enabled, starting the download again should skip downloading the parts that were already downloaded* |
| `Segment fetch failed : Status 400` (or another number)<br>`Error downloading media file with fetch: 404` (or another number) | <ul><li>The add-on made a request that the server rejected.</li></ul> | <ul><li>Check the 3 digit code, then go [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) for more information about what is happening.</li></ul> |
| `Cannot find the corresponding request's info in the request history.`<br>`can't access property "find", requests[url][selectedSizeIndex].responseHeaders is null` | <ul><li>The add-on saw your media request, but no information associated with it and can't reproduce it</li></ul> | <ul><li>Restart your browser and try again</li><li>Clear your browsing data and try again</li></ul> |
| `AdaptationSet missing SegmentTemplate` | <ul><li>This file can't be downloaded yet, as I could not access any website that actually hosts this format | <ul><li>Update the add-on to version 3.6.2 or above.</li></ul> |


## ❓️ The add-on doesn't detect my media!

> 💡 Make sure you followed the procedure in the [step by step usage guide](https://github.com/helloyanis/media-downloader-unleashed/wiki/Start-using-the-add-on) and that you are NOT trying to download a YouTube video. YouTube uses their own streaming system which they change regularly, and I recommend using [yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#readme) for that.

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

---

# If your error is still not solved, or not on this page

If reading this page doesn't solve the error, you can report the problem to me, with as much info as possible (Error name, the website you are downloading from, etc) in one of the following ways :

- [GitHub issues](https://github.com/helloyanis/media-downloader-unleashed/issues) (Public, needs an account, and I can get back to you if I need more details)
- [E-mail](mailto:mediadownloaderunleashed@xn--3s8h30f.ws) (Private, I can get back to you if I need more details)
- [Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSdXpVKZaJm-Yk6DmnkFZHxPLRH4xK51uk7NeioKJ8CxZbxXVA/viewform) (Private, I can only get back to you if you include your email or another way to contact you)