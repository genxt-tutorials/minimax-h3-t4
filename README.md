# MiniMax H3 on Colab's T4

Make short videos with sound from words or from a picture, on Google's 16 GB T4 card. This is the notebook from the Genxt Tutorials video.

**[Open the notebook in Google Colab](https://colab.research.google.com/github/genxt-tutorials/minimax-h3-t4/blob/main/MiniMax-H3-T4.ipynb)**

**[Find your own 16 GB graphics card in our guide](https://genxt-tutorials.github.io/minimax-h3-t4/)**: 80 models, desktop and laptop, compared with the T4. Only the T4 was measured. The rest are estimates.

## Before you start

- **Read the [H3 license](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE).** It does not cover use in the United States, the European Union, the United Kingdom or South Korea. That counts for you and for the Colab machine. The first cell looks up the machine's country and stops if it is on that list. A lookup is only a precaution, it does not give you permission.
- **The free plan has limits.** A free account can get a T4 when one is available. Google doesn't promise one, and sessions can end early. We used a T4 on a paid plan.
- **Nothing touches your Google Drive.** Everything sits on the temporary disk and is gone when the session ends, so download each clip you want to keep.

## Steps

1. Open the notebook with the link above and sign in with a Google account.
2. Choose **Runtime → Change runtime type → T4 GPU**. Leave high memory off. Save.
3. **Cell 1** checks the card and the country. Tick **allowed** only if the license covers you.
4. **Cell 2** downloads about 34 GB of files. This took a little over four minutes for us.
5. **Cell 3** makes a clip. Run it once without changing anything to see that it works.
6. **Cell 4** downloads the MP4.
7. When you're done, choose **Runtime → Disconnect and delete runtime**.

## Make your own

| You want | Set this in cell 3 |
| --- | --- |
| A clip from words | **picture**: none. Write **visual** and **sound**. |
| Bring a picture to life | **picture**: first frame. Describe what moves. Match **shape** to your picture. |
| A face in the picture | The same, with **shape** 864x480 or 480x864 (480p). It takes two to three times as long, and the eyes hold up much better. |
| Your product somewhere new | **picture**: reference. Write `<Picture 1>` where you name the product. This downloads another model. |
| About five seconds | **frames**: 124 |
| Another try | Change **seed**. The same settings show the saved clip again. |

**Sizes.** In the video, 360p means 640x352 or 352x640, and 480p means 864x480 or 480x864. Upright pictures use 352x640 or 480x864. Only upload pictures you have permission to use.

## Which speed

**quality** q4 with **speed** pi2 is the fastest setup we tested with a picture. pi4, lx4 and lx8 take more steps. base is plain H3 with no speed-up. For HyperFlow Flash, set **quality** to flash.

The notebook has the versions that fit these simple menus, so a few from the video are missing. Every time we measured is in [times.csv](times.csv), marked 360p or 480p: seconds to generate the clip and turn it into a playable file, without the download, loading the model or reading the prompt.

## If something goes wrong

- **"The card ran out of memory":** pick fewer frames or a smaller shape. While it reads a long prompt, the notebook already frees more memory and tries again by itself.
- **No T4 to choose:** Colab has none free for your account right now. Try again later.
- **The clip has a mistake:** change the seed before you change the words.

## Credits

The card list is adapted from the [RightNow GPU Database](https://github.com/RightNow-AI/RightNow-GPU-Database) under the Apache 2.0 license, included here as `LICENSE-data.txt`.

The three-step method builds on [Hirokazu's Colab experiment](https://gist.github.com/hirokazu/f94c539ba208784c9ec9cfc18acffd73). The models, speed-ups and loaders belong to their makers and are linked at the end of the notebook. No model files are stored here.
