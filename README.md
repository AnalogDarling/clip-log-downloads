# Clip Log (beta)

Clip Log keeps all your Twitch clips and VODs in one place on your own computer. Type in your channel name, and it downloads your clips so you can search, watch and sort them any time, even offline.

This page only holds the finished downloads. Clip Log is a small beta, so expect a few rough edges. It isn't made by or connected to Twitch. Use it for your own channel, and check that downloading is OK under Twitch's terms.

## Install it on Windows 10 or 11

1. Open the [latest version](https://github.com/analogdarling/clip-log-downloads/releases/latest) and download the zip with "Windows" in its name.
2. Right-click the zip and choose **Extract All**.
3. Open the Clip Log folder and double-click **Clip Log.exe**. Leave the other files next to it.
4. If you see "Windows protected your PC", click **More info**, then **Run anyway**.

Windows warns you because Clip Log isn't signed, which means no paid certificate says who made it. Only open a copy that came from this page or straight from me.

**Mac:** there's no Mac download here yet.

## Update it

In Clip Log, choose **Help > Check for Updates**. It only checks when you ask. Your clips and settings stay where they are.

## Programs packed inside

Clip Log runs two free programs made by other people. They are separate programs, unchanged, and each keeps its own license. You may copy, change and share them under those licenses. Clip Log's own code is not open source.

| Program | License | Source code |
| --- | --- | --- |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) 2026.12.12, the ready-made Windows program | GNU GPL 3.0 or later as a whole. yt-dlp's own code is under the Unlicense. | [Source for this version](https://github.com/yt-dlp/yt-dlp/releases/download/2026.12.12/yt-dlp.tar.gz), [parts inside it and where they come from](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/THIRD_PARTY_LICENSES.txt) |
| [ffmpeg](https://ffmpeg.org) 6.1.1, the "essentials" Windows build by [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) | GNU GPL 3.0 | [Source for this version](https://github.com/FFmpeg/FFmpeg/tree/e38092ef93). The libraries built into it, with their versions, are listed in `ffmpeg-README.txt`. |

The full license texts come with the app, in the `resources` folder: `yt-dlp-GPLv3.txt`, `yt-dlp-LICENSE.txt`, `yt-dlp-THIRD_PARTY_LICENSES.txt`, `ffmpeg-LICENSE.txt` and `ffmpeg-README.txt`. Both programs come without any warranty.

If a source link stops working, [open an issue](https://github.com/analogdarling/clip-log-downloads/issues) and I'll fix it.

The app itself is built with [Electron](https://github.com/electron/electron) (MIT license). Its license and those of the parts in it are in `LICENSE` and `LICENSES.chromium.html`, next to Clip Log.exe.
