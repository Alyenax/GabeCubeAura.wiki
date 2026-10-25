# Artwork on the light bar

Artwork carries a running game's image colours onto the 17-pixel bar. It reads local Steam artwork, including local custom replacements and images assigned to non-Steam shortcuts. A SteamGridDB key is not needed to sample an image that already exists in Steam.

![Simulated native light bar carrying local game artwork colours](https://raw.githubusercontent.com/Alyenax/GabeCubeAura/main/docs/media/public/strip-artwork.gif)

*Rendered plain-front model; local example artwork, not measured optical colour.*

## Set it up

1. Open **Settings → Display Light → Display** and choose **Artwork** for games or the current game's exception.
2. Open **Display Light → Effects** and select Artwork in **Effect to configure**.
3. Choose Library Hero, Header or Capsule in **Steam image**.
4. Start with automatic row selection. For a more specific result, choose a sample row or adjust **Vertical position**; the preview marks the sampled row.
5. Adjust **Artwork colour intensity** if desired and inspect the exact 17-colour preview.

Source and sample position are remembered for each game. A game's transparent Library Logo is not a suitable full image for sampling and is not offered as a bar source.

## Colour and source behaviour

Colour intensity changes perceptual vibrance: 0% is greyscale, 100% retains the normal rendering, and a protected boost is available above that. Global day/night brightness remains separate. The physical diffuser blends neighbouring pixels, so the bar will look softer than the colour chips in Decky.

The quick panel can show the active image and sampled palette. Opening it does not initiate an online artwork search or a conversion job. If a replacement does not appear, check that Steam saved it for the selected game and try sampling again.

## Artwork versus launch effects and Faceplate artwork

The permanent Artwork display uses a sampled row. [Game Launches](https://github.com/Alyenax/GabeCubeAura/wiki/Events-and-Game-Launches) extracts a small palette for a temporary sequence and has its own source settings. Changing one does not silently configure the other.

The optional matrix uses [Faceplate Artwork and Pixel Studio](https://github.com/Alyenax/GabeCubeAura/wiki/Faceplate-Artwork), which prepares full images or animations. Its **Faceplate image projection** bar mode samples the original prepared image before Dashboard text. Animated projection uses stable averaged colours; it does not promise frame-by-frame synchronisation with the GIF playing on the panel.

If the image is missing, check local Steam artwork and the selected AppID before adding an API key. Online artwork browsing is a separate, optional Faceplate workflow.
