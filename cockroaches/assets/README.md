# Jhaplu, Paplu and Taplu cutouts

The renderer and Studio use `jhaplu.png`, `paplu.png`, and `taplu.png`, with real alpha transparency. Hindi names are the public character IDs; the original audio folders keep their source filenames (`joey`, `deedee`, `marky`). The user’s originals remain untouched.

Created on 2026-10-28 with the built-in image-generation editing tool, using character references. This reconstructs clean full-body cutouts where the available files contained a meme caption, overlap, or baked checkerboard. No runtime image-generation API is required for these bundled assets. Final copies also live in `apps/web/public/characters/`.

## Edit prompts

- **Jhaplu:** Preserve the pink striped Joey reference, purple lips, mismatched eyes, moustache, antennae, gloves, and cheerful open-arm pose. Remove the baked checkerboard. Keep the entire body with 5% transparent margin, real alpha, no text, shadow, or redesign.
- **Taplu:** Preserve the green face, gray striped body, pink eyes, thin tangled antennae, and clenched fists from the Marky reference. Remove the baked checkerboard and blank side area. Keep the entire body with 5% margin, real alpha, no redesign or added elements.
- **Paplu:** Extract the leftmost orange-faced character with blue/purple striped body and green eyes from the trio reference. Reconstruct overlapped contours and exclude both other characters. Full body, smiling, hands open, true alpha, 5% margin. No text, logos, or checkerboard.

References used for the edits:

- [Jhaplu / Joey reference](https://www.clipartmax.com/png/middle/63-632944_oggy-cockroach-drawing-cartoon-deviantart-oggy-and-the-cockroaches-joey.png)
- [Taplu / Marky reference](https://www.clipartmax.com/png/middle/337-3378938_oggy-marky-marky-oggy-et-les-cafards.png)
- [Trio reference](https://www.pngkit.com/png/detail/86-863120_oggy-and-the-cockroaches-joey-in-love-download.png), retained as `trio.png`

The files above are the project’s durable copies. Existing fictional-character artwork is referenced, not claimed as a new original character design. These source pages do not establish a blanket redistribution license.
