# BioPINN training data

Training data of **BioPINN: Biophysics-Informed Neural Network for Epithelial Tissue Fluidization**, by Sahil Islam et al.,
Indian Institute of Technology Hyderabad. BioPINN itself runs in the browser: https://thesahilgit.github.io/biopinn/

The data are cell shapes from vertex model simulations of epithelial tissues, from solid-like to fluid-like.

## Files

`training/Batch<n>.txt`: one simulated tissue per file, 643 files. Each file has 256 lines, one per cell. The number is the
shape factor of the cell,

    q = perimeter / sqrt(area)

`n` in the file name gives the parameters of the simulation:

| Parameter | Value |
|---|---|
| gamma | -0.5 + 0.00075 n |
| beta | 0.05 |
| target shape index | q0 = -gamma / (2 beta) = 5 - 0.0075 n |

`n` runs from 1 to 1001, but not every number is there. For example, `Batch203.txt` has gamma = -0.34775 and q0 = 3.4775.

## Classes used for training

The solid-fluid transition is at q0 = 3.81. Tissues close to it were not used for training.

| Class | q0 | n | Files |
|---|---|---|---|
| fluid-like | 3.90 to 4.81 | 26 to 146 | 80 |
| solid-like | up to 3.48 | 203 to 1001 | 507 |
| not used | 3.48 to 3.90, and above 4.81 | 147 to 202, and 1 to 25 | 56 |

## Reading the data

With Python and numpy, from this folder:

```python
from pathlib import Path
import numpy as np

solid, fluid = [], []
for file in Path("training").glob("Batch*.txt"):
    n = int(file.stem[5:])
    q0 = 5 - 0.0075 * n
    q = np.loadtxt(file)          # shape factors of the 256 cells
    if q0 <= 3.48:
        solid.append(q)
    elif 3.90 <= q0 <= 4.81:
        fluid.append(q)

print(len(solid), "solid-like and", len(fluid), "fluid-like tissues")    # 507 and 80
```
