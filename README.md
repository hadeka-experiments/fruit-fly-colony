# Fruit fly colony

A living Drosophila colony that runs in real time on GitHub Pages: eggs, larvae, pupae and adults that court, mate, lay eggs, sleep, age and die, with real genetics and a whole-brain spiking model built on the FlyWire connectome.

The colony lives in `colony.json`. Whenever anyone opens the page, it works out everything that happened since the last saved moment, half a minute at a time, so life goes on while the site is closed.

## Put it online

1. Create a new **public** repository on GitHub (for example `fly-colony`).
2. Upload every file from this folder, keeping the `data` folder. Each file is under GitHub's 25 MB web upload limit.
3. Add the daily workflow. GitHub's web uploader often skips the hidden `.github` folder, so create it by hand: **Add file → Create new file**, type the name `.github/workflows/advance.yml`, paste the contents of that file from this folder, and commit.
4. Turn on Pages: **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**. After a minute the site is at `https://YOUR-NAME.github.io/fly-colony/`.

## Save changes from the website (owner only)

Visitors watch the colony read-only. To tap the vial, change the incubator, flip vials or order stocks, the page needs permission to write `colony.json`:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories** → this repository.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Generate, copy the token, and paste it in the page under **Owner access → Save token**. Do this once on each device you use. The token stays in that browser's local storage and is sent only to api.github.com.

The page saves to the repository after every change you make and at most every 10 minutes while it is open.

## The daily workflow

`.github/workflows/advance.yml` runs `advance.js` once a day, advances the colony to that moment and commits `colony.json`. It is optional: the page catches up by itself either way, the workflow just keeps the saved state recent so the page opens fast. You can also run it from the **Actions** tab with **Run workflow**. If the commit step fails with a permissions error, set **Settings → Actions → General → Workflow permissions → Read and write permissions**. GitHub may pause scheduled workflows in repositories with no activity for 60 days; the page still works without it.

## Files

- `index.html`: the page
- `sim.js`: the colony model (life cycle, behaviour, genetics); also used by `advance.js`
- `brain.js`: the leaky integrate-and-fire brain model (Shiu et al., Nature 2024), run in a Web Worker
- `data/conn.part1.bin`, `data/conn.part2.bin`: the FlyWire v783 connectivity, gzip-compressed and split in two
- `data/meta.bin`, `data/dict.json`: neuron ids, cell types and classes (FlyWire annotations, Schlegel et al., Nature 2024)
- `colony.json`: the colony's saved state
- `advance.js`, `.github/workflows/advance.yml`: the daily advance

The page's last section, "What is real here?", lists which parts come from published data and which are approximations.
