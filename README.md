# BioPINN training data

Training data of **BioPINN: Biophysics-Informed Neural Network for Epithelial Tissue Fluidization**, by Sahil Islam et al.,
Indian Institute of Technology Hyderabad.

## What a batch is

One batch is one simulated tissue of 256 cells. The number in the file name is the number of the simulation: the tissues go
from fluid-like (low numbers) to solid-like (high numbers).

## Structure

```
training/
  Batch1.txt
  Batch2.txt
  ...
  Batch1001.txt
```

- 643 files, one per batch. The numbers run from 1 to 1001, and some are missing.
- Each file has 256 lines, one per cell.
- Each line is one number, the shape factor of the cell: perimeter / sqrt(area).
