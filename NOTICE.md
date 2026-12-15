# Notices

## The 3D model files (`models/`)

- `zanatomy_male.glb`, `zanatomy_female.glb` and their `.json` part lists contain Z-Anatomy and are adapted
  works shared under **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)**: you may copy, change and
  share them, including commercially, if you give credit (below), say what you changed, and share your version
  under the same licence.
- `hra_*.glb` and their `.json` part lists are adapted from CC BY 4.0 data (NIH Human Reference Atlas,
  BodyParts3D, credited below) with anatome360's own fill-in shapes; `builtin_*` files are anatome360's own
  simplified bodies. These are © anatome360, all rights reserved, apart from the credited CC BY 4.0 data in them.

Use of these files does not imply endorsement by any of the creators below.

## Data credits

- **Human Reference Atlas (HRA) 3D Reference Object Library — united male and female organs**: Kristen Browne, Heidi Schlehlein, Bruce W. Herr II, Ellen M. Quardokus, Andreas Bueckle, Katy Börner; Human Reference Atlas / HuBMAP consortium. <https://github.com/hubmapconsortium/ccf-releases>. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  3D models created by Kristen Browne for the 3D Printing and Biovisualization program (OCICB, NIAID). HuBMAP is funded by the NIH Common Fund. Use does not imply endorsement by NIH, HuBMAP or the authors.
  Changes: Converted to millimetres / Z-up, scaled to the viewer's body height, simplified for smooth display, grouped into body systems and layers. For this website the models were also simplified (fewer triangles) and compressed.
- **BodyParts3D**: © The Database Center for Life Science (DBCLS). <https://dbarchive.biosciencedbc.jp/en/bodyparts3d/>. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International.
  Changes: Re-oriented and scaled to the NIH atlas body; arms bent to the atlas arm pose; parts trimmed where they would poke through the atlas skin; grouped into body systems and layers. For this website the models were also simplified (fewer triangles) and compressed.
- **Z-Anatomy**: Gauthier Kervyn, Marcin Zielinski, Lluis Vinent (Z-Anatomy). <https://www.z-anatomy.com/>. Licence: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  Z-Anatomy is based on BodyParts3D, © The Database Center for Life Science (DBCLS); brain models from Brainder and white matter from the University of Washington; cranial nerves from the University of Dundee (CAHID), CC BY 4.0. The NonCommercial inner-ear (University of Dundee) and kidney (Lissie Cowley) models are not used. Use does not imply endorsement by the creators.
  Changes: Exported from the Z-Anatomy Blender file: label, insertion-area and region objects left out; vessels and nerves turned into tubes; inner ear and kidney left out; converted to millimetres; grouped into body systems and layers; coloured by tissue. For the female body: male-only parts left out, the urethra rebuilt to a woman's length, the testicular vessels kept down to the pelvic brim as the ovarian vessels, and the ureters bent to her bladder. For this website the models were also simplified (fewer triangles) and compressed.

## The viewer and the simulations

The condition simulations and region data (`data/anatome.json`) and the viewer code (`index.html`,
`assets/`) are © anatome360, all rights reserved. ICD-10 codes link to the World Health Organization's ICD-10
browser; anatome360 is not affiliated with WHO. The viewer includes
[three.js](https://threejs.org/) (MIT licence, © 2010-2026 three.js authors) and the meshoptimizer decoder
(MIT licence, © 2016-2026 Arseny Kapoulkine). Reading PDF reports uses
[pdf.js](https://mozilla.github.io/pdf.js/) (Apache License 2.0, © Mozilla Foundation and contributors; licence
text: https://www.apache.org/licenses/LICENSE-2.0), loaded only when someone imports a PDF; it is unmodified.

## Privacy

No accounts, no cookies, no analytics. GitHub Pages records visitors' IP addresses for security; see GitHub's
privacy statement.

**Your results ("My results") never leave your device.** Blood and urine tests, biopsy reports, DEXA results and
any report PDF you open are read inside your browser tab only. The site has no server to send them to, and its
security policy (`connect-src 'self'`) stops the page from contacting any other site. Nothing is stored:
closing or reloading the page forgets them. If you choose *Save to a file*, the file is written to your own
device (not encrypted; keep it private) and only you can open it again.
