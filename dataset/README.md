# Dataset Manifests for TruthLens

This folder defines the exact GenImage subset used in the paper. The images themselves are **not redistributed**: they come from GenImage and ImageNet and remain under their original licence terms.

| File | Images | Real | AI-generated |
|---|---|---|---|
| `train.csv` | 100,000 | 50,000 | 50,000 |
| `val.csv` | 16,000 | 8,000 | 8,000 |
| `test.csv` | 16,000 | 8,000 | 8,000 |

Columns:

- `file`: path of the processed image inside the subset (256×256 JPEG, quality 95)
- `split`: `train`, `val` or `test`
- `label`: 0 = real, 1 = AI-generated
- `label_name`: `real` or `fake`
- `generator`: GenImage generator folder the image was drawn from (ADM, BigGAN, GLIDE, Midjourney, SD14, SD15, VQDM, Wukong)
- `class9`: nine-class target (0 = real, 1–8 = generator)
- `source_path`: original GenImage file

`CS4085_Dataset_Generation_Code.ipynb` rebuilds the subset from GenImage (https://github.com/GenImage-Dataset/GenImage) with seed 42.
