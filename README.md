# Visuals

Videos by Faedriel. The FAE LIVE videos are here as layers, so an editor can rebuild or recut them.

## FAE LIVE, in layers

FAE LIVE is Fae live coding a song over her own dancing body. Three videos are split into layers, each in its own folder:

- `fae-live/ghost-handshake`, 60 s
- `fae-live/doll-firmware`, 60 s
- `fae-live/comet-segfault`, 46.5 s

Every layer is 1620x1080 at 30 fps and runs the full length of its video, so the layers line up frame for frame. Stack them in this order, bottom to top:

| # | layer | what's in it |
|---|---|---|
| 1 | picture | her camera views and the window take, with all their effects, and the little windows that pop up on her |
| 2 | veil | the dark gradient behind her code (it swaps sides when the code does) |
| 3 | numbers | her body as data (skeleton, joint brackets with height and speed), the data panels, the console |
| 4 | notes | the notes leaving the code to orbit her head, the kick rings, the scope along the bottom. Set this layer to **Screen** |
| 5 | code | her editor: the code, its highlights and meters, the caret |
| 6 | title | the song's title (first bar and a half) and the bar counter |

### How the files work

GitHub takes files up to 100 MB, so everything here is H.264 .mp4.

`_1_picture.mp4` is the picture. It has no transparency.

Every other layer comes as a pair. `_fill.mp4` holds its colour and `_matte.mp4` its transparency as greyscale, where white shows and black is clear. Put the matte on the track above its fill and use it as a luma track matte (Premiere: Track Matte Key, Composite Using set to Matte Luma; After Effects: Track Matte set to Luma). To turn a pair back into one file with real transparency:

```
ffmpeg -i doll_firmware_5_code_fill.mp4 -i doll_firmware_5_code_matte.mp4 -filter_complex "[1:v]format=gray[a];[0:v][a]alphamerge" -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le doll_firmware_5_code.mov
```

The doll-firmware and comet-segfault folders also hold `_song.wav`, the song, and `_finished.mp4`, the finished video for reference.

Lossless versions of every layer with real transparency (QuickTime PNG .mov) are over a gigabyte per video, too big for GitHub.

Good to know:

- Every layer already fades out at the end, the same way the finished video does.
- In the finished video, her body's numbers are drawn into the picture before her visual effects run, so they bend along with her in a few bars. In the layers they sit on top, untouched, which makes the stack very close to the finished video but not identical.
- The finished videos also get a finishing pass over everything: a soft bloom, a one-pixel colour fringe, fine moving grain and a vignette. In ffmpeg it is:

  ```
  format=gbrp,split=2[o][b];[b]curves=all='0/0 0.6/0 1/1',gblur=sigma=16[bl];[o][bl]blend=all_mode=screen:all_opacity=0.42,rgbashift=rh=-1:bh=1,noise=alls=5:allf=t,vignette=angle=PI/5.5,format=yuv420p
  ```

## KORE DUEL

`kore-duel/KORE DUEL (Miku-Maxxing).mp4` is a 1080p copy. The 4K original (959 MB) is too big for GitHub.
