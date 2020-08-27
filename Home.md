The AER Line File Parameter Database contains AER and TES input spectoscopic line parameter databases built from [HITRAN](http://www.hitran.com/) and from other community resources.  Please see our [reference and publications](https://github.com/AER-RC/AER_Line_File/wiki/References-and-Publications) list for more details.

- Full Spectral Range: 0-25232 cm<sup>-1</sup>; 44607-57028 cm<sup>-1</sup>
- The current AER version [`aer_v_3.7`](https://zenodo.org/record/3837550) is built from [HITRAN2012](https://www.cfa.harvard.edu/hitran/Download/HITRAN2012.pdf) with notable exceptions for H<sub>2</sub>O, CO<sub>2</sub>, CH<sub>4</sub>, O<sub>2</sub>.
- The line files have been converted from HITRAN `f160` to HITRAN `f100` format.
- The line list covers the full HITRAN spectral region and is provided both as one **total line list** (`line_file/*`) and as separate **individual line lists for each molecule** (`line_files_by_molecule/*`)
- Separate H<sub>2</sub>O isotope line files have been provided (i.e. for HDO retrievals).  