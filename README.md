# Smart microscopy simulation

**Question:** When a fast overview image decides which cells get a detailed image, which infected cells are missed, and does the way the cells are outlined matter?

**Answer:** _[two sentences, written last]_

![Missed cells against images taken](results/missed_vs_images.png)

## What it does

1. Outlines cells in a coarse overview image, once with Fiji and once with Cellpose-SAM.
2. Finds bright bacteria and chooses the cells next to them.
3. Compares the chosen cells with _[number]_ infected cells that I marked by hand in the detailed image.

A third method uses the bacteria only, with no cell outlines, to test whether outlining is needed.

## Results at the limit I fixed beforehand (k = 3)

| Method | Found | Missed | Images taken |
|---|---|---|---|
| Fiji | | | |
| Cellpose-SAM | | | |
| No outlines | | | |

## Run it

Download `C2` and `C3` (`_lowres` and `_highres`) from the dataset below into `data/`, then:

    pip install -r requirements.txt
    python compare.py
    pytest

`fiji_segment.ijm` runs in Fiji. `cellpose_segment.ipynb` runs in Google Colab with a GPU.

## Limits

- One field of view, one sample and one person's hand marks.
- The overview is the detailed image averaged 4 x 4. A real 5x objective would also blur the image.
- No microscope was controlled.
- _[one limit I noticed myself]_

## Credits and how it was made

- Images: Hannah S. Heil, [HeLa Cells with Bacterial Infection](https://doi.org/10.5281/zenodo.21099152), CC BY 4.0.
- Starting point: her [Smart Microscopy Exercise](https://github.com/HannahSHeil/Smart-Microscopy-Exercise) (MIT), which gave the idea and the bacteria rule. The hand-marked check, the comparison and the no-outline test are additions.
- Claude (Anthropic) helped plan the project and drafted the code examples. I marked the cells, chose the settings, ran and checked every step, and wrote the conclusions.
