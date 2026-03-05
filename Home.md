The AER Line File Parameter Database contains AER and TES input spectoscopic line parameter databases built from [HITRAN](http://www.hitran.com/) and from other community resources.  Please see our [reference and publications](https://github.com/AER-RC/AER_Line_File/wiki/References-and-Publications) list for more details.

- Full Spectral Range: 0-25232 cm<sup>-1</sup>; 44607-57028 cm<sup>-1</sup>
- The [current AER version](https://zenodo.org/record/18881607) is built from [HITRAN2020](https://hitran.org/media/refs/HITRAN-2020.pdf) with notable exceptions for H<sub>2</sub>O, CO<sub>2</sub>, CH<sub>4</sub>, O<sub>2</sub>.
- The line files have been converted from HITRAN `f160` to HITRAN `f100` format.
- The line list covers the full HITRAN spectral region and is provided both as one **total line list** (`line_file/*`) and as separate **individual line lists for each molecule** (`line_files_by_molecule/*`)
- The line list does not include isotope 7 of O<sub>2</sub>, and isotopes 10, 11, 12 of CO<sub>2</sub>.  
