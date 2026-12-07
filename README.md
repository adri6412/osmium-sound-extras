# osmium-sound-extras

Downloadable extras for Osmium Sound devices (x86 and Raspberry, same files: they are
architecture independent). Only what is served from the store lives here; the animations
and VU skins that ship preinstalled stay in the image repositories.

- `anim-store/`  Now Playing animations (see its README) -> `file.osmiumsound.it/anim/`
- `vu-store/`    VU meter skins (see its README)         -> `file.osmiumsound.it/vu/`
- `native-ui-qt/tools/`  packers (`anim-store.py`, `vu-skin-build.py`) and the procedural
  asset generators used by the store scenes (`np-anim/`).

Publishing is manual on purpose (it reaches every device): run the workflow
**Publish the animation store** or **Publish the VU meter store**. They pack, index,
sign the catalogue with the OTA key the devices trust and upload to R2.

Required repository secrets: `OTA_SIGNING_KEY`, `R2_ACCESS_KEY_ID`,
`R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT`.
