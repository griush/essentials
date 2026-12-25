# fsim-assets

The Earth, the sky and the 3D models of [fsim](https://github.com/griush/fsim). It's a submodule of the game, in `assets/`, and the build copies these files to the `data/` folder. The game also works without any of them, but then the planet is only sea and the sky has no stars.

The large files need [Git LFS](https://git-lfs.com).

| Folder   | What it is                                              |
| -------- | ------------------------------------------------------- |
| `earth`  | the coarse Earth, all airports, and what grows where    |
| `sky`    | the stars and the Moon                                  |
| `packs`  | 3D models and materials, ready for the game             |
| `models` | 3D models as their authors made them. Not in git: 176 MB. |

`earth/plants.txt` is written by hand, and explains itself. Don't edit the other files in `earth`, `sky` and `packs`, as tools in the game's repository make them from public data. Run them there:

| File                     | Made by                     | Source                                                              |
| ------------------------ | --------------------------- | ------------------------------------------------------------------- |
| `earth/world.terrain`    | `build/terrain world`       | Copernicus, ESA WorldCover and OpenStreetMap, see the README of fsim |
| `earth/world_colors.bin` | `build/terrain world`       | NASA's Blue Marble                                                  |
| `earth/airports.txt`     | `build/terrain airports`    | OurAirports, public domain                                          |
| `earth/timezones.txt`    | by hand, from `zone.tab`    | IANA time zone database, public domain                              |
| `sky/stars.bin`          | `odin run tools/stars`      | Yale Bright Star Catalogue, 5th edition                             |
| `sky/moon.jpg`           | downloaded                  | NASA's CGI Moon Kit                                                 |
| `packs/ground.pack`      | `build/terrain materials`   | Poly Haven, CC0. The pack says which one each material is.          |
| `packs/trees.pack`       | `./build.sh packs`          | Poly Haven, CC0. By Rob Tuytel and Rico Cilliers.                   |

To make the trees again, download [the fir](https://polyhaven.com/a/fir_tree_01), [the pine](https://polyhaven.com/a/pine_tree_01) and [the jacaranda](https://polyhaven.com/a/jacaranda_tree) as glTF, and unzip each to a folder with its name in `models/vegetation`, here. The list of models and their tags is in `tools/packs/main.odin` of fsim. For a tree, the tag `tree` puts it in forests, and the others say where: they are those of `earth/plants.txt`.

To add a file that the game needs, also add it to the list in `build.sh` and `build.bat`.
