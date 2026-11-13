# tools/compass-helper/

A standalone page for tuning the almanac compass panel: where to crop the
house photo, where the ring sits, and how the text and sun/moon overlay
look. Open `index.html` in a browser (no server needed). Nothing here is
deployed.

- `MiCasa-uncropped.jpg` -- the 1600x984 photo the helper works on (the
  version before the 30% crop now deployed as
  `roles/api/files/MiCasa.jpg`).
- Click the house's centre, choose a crop %, and the page prints the crop
  offsets (left/top, in pixels) and the `api_compass_center_x_pct` /
  `_center_y_pct` / `_radius_pct` values for
  `inventory/group_vars/api/vars.yml`.

The overlay mirrors `render_compass_svg` in
`sensors-backend-fastapi/app/services/almanac.py`, which was ported from
this page's 2026-11-07 settings. The colours and sizes are constants at
the top of that file's rendering section; change them here first to
preview. Two differences:
- The page measures text exactly. The backend estimates text width per
  character, so its wrap points can land a word earlier.
- The page's sun/moon positions are sample values typed in. The backend
  uses live astral positions.

To apply a new crop: `sips --cropOffset <top> <left> --cropToHeightWidth
<height> <width> MiCasa-uncropped.jpg --out ../../roles/api/files/MiCasa.jpg`,
then paste the three printed values into `vars.yml` and redeploy with
`--limit api`.
