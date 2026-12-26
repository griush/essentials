# fsim-assets

The Earth, the sky and the 3D models of [fsim](https://github.com/griush/fsim). It's a submodule of the game, in `assets/`, and the build copies these files to the `data/` folder. The game also works without any of them, but then the planet is only sea and the sky has no stars.

The large files need [Git LFS](https://git-lfs.com).

| Folder   | What it is                                              |
| -------- | ------------------------------------------------------- |
| `earth`  | the coarse Earth, all airports, and what grows where    |
| `sky`    | the stars and the Moon                                  |
| `packs`  | 3D models and materials, ready for the game             |
| `models` | 3D models as their authors made them. Not in git: 176 MB. |

`earth/plants.txt` is written by hand, and explains itself. Don't edit the other files by hand, as the game and the tools in its repository make them:

| File                     | Made by                     | Source                                                              |
| ------------------------ | --------------------------- | ------------------------------------------------------------------- |
| `earth/world.terrain`    | `build/terrain world`       | Copernicus, ESA WorldCover and OpenStreetMap, see the README of fsim |
| `earth/world_colors.bin` | `build/terrain world`       | NASA's Blue Marble                                                  |
| `earth/world_lights.bin` | `build/terrain lights`      | NASA's Black Marble 2016                                            |
| `earth/airports.txt`     | `build/terrain airports`    | OurAirports, public domain                                          |
| `earth/timezones.txt`    | by hand, from `zone.tab`    | IANA time zone database, public domain                              |
| `sky/stars.bin`          | `odin run tools/stars`      | Yale Bright Star Catalogue, 5th edition                             |
| `sky/moon.jpg`           | downloaded                  | NASA's CGI Moon Kit                                                 |
| `packs/default.pack`     | the ground: `build/terrain materials`. The models: in the game, with F7 | Poly Haven, and a spruce by Alter '49. All CC0, and the pack says who made each thing. |

To add models to a pack, or change them, open F7 in the game while it runs from its source code: it saves the packs here too. Only glTF files work, and the originals can stay in `models/`. For a tree, the tag `tree` puts it in forests, and the others say where: they are those of `earth/plants.txt`. The trees are [the fir](https://polyhaven.com/a/fir_tree_01), [the pine](https://polyhaven.com/a/pine_tree_01), [the jacaranda](https://polyhaven.com/a/jacaranda_tree) and [the spruce](https://alter49movie.gumroad.com/l/proforestpack).

To add a file that the game needs, also add it to the list in `build.sh` and `build.bat`.
