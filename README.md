# Visuals

Videos by Faedriel. The FAE LIVE videos are here as layers, so an editor can rebuild or recut them.

## FAE LIVE, in layers

FAE LIVE is Fae live coding a song over her own dancing body. Three videos are split into layers:

- **ghost handshake**, 60 s
- **doll firmware**, 60 s
- **comet segfault**, 46.5 s

The files are in this repo's **Releases**, one release per video.

Every layer is 1620x1080 at 30 fps and runs the full length of its video, so the layers line up frame for frame. Stack them in this order, bottom to top:

| # | layer | what's in it | format |
|---|---|---|---|
| 1 | picture | her camera views and the window take, with all their effects, and the little windows that pop up on her | H.264 .mp4 |
| 2 | veil | the dark gradient behind her code (it swaps sides when the code does) | QuickTime PNG .mov with alpha |
| 3 | numbers | her body as data (skeleton, joint brackets with height and speed), the data panels, the console | QuickTime PNG .mov with alpha |
| 4 | notes | the notes leaving the code to orbit her head, the kick rings, the scope along the bottom. Set this layer to **Screen** | QuickTime PNG .mov with alpha |
| 5 | code | her editor: the code, its highlights and meters, the caret | QuickTime PNG .mov with alpha |
| 6 | title | the song's title (first bar and a half) and the bar counter | QuickTime PNG .mov with alpha |

Each release also has the song as a WAV and the finished video for reference.

Good to know:

- Every layer already fades out at the end, the same way the finished video does.
- In the finished video, her body's numbers are drawn into the picture before her visual effects run, so they bend along with her in a few bars. In the layers they sit on top, untouched, which makes the stack very close to the finished video but not identical.
- The finished videos also get a finishing pass over everything: a soft bloom, a one-pixel colour fringe, fine moving grain and a vignette. In ffmpeg it is:

  ```
  format=gbrp,split=2[o][b];[b]curves=all='0/0 0.6/0 1/1',gblur=sigma=16[bl];[o][bl]blend=all_mode=screen:all_opacity=0.42,rgbashift=rh=-1:bh=1,noise=alls=5:allf=t,vignette=angle=PI/5.5,format=yuv420p
  ```

- QuickTime PNG keeps the alpha lossless and opens in Premiere, After Effects, Resolve and Final Cut. If an app won't take it, convert a layer to ProRes 4444:

  ```
  ffmpeg -i ghost_handshake_5_code.mov -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le ghost_handshake_5_code_prores.mov
  ```

## KORE DUEL

KORE DUEL (Miku-Maxxing) is in the `kore-duel` release.
