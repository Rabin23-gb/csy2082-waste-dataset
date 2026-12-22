# CSY2082 AS2 – Packaging Waste Dataset (own photographs)

Dataset for the CSY2082 Introduction to AI Assessment 2 notebook *Packaging Waste Classifier* (University of Northampton).

## Contents
| Path | Description |
|---|---|
| `dataset_own_photos.zip` | Archive downloaded automatically by the notebook (`DATASET_REPO_ZIP`). |
| `dataset/own/` (inside the zip) | 101 own smartphone photographs (resized to ≤512 px, EXIF/location data removed). |
| `dataset/metadata.csv` (inside the zip) | 772 records: own photos **and** the curated public images (`filepath, label, item_id, source, split, original_file`). |

## Categories and split (own photos, split by physical item)
| Category | Train | Validation | Test |
|---|---|---|---|
| Drinks can | Fanta, Sprite | Dr Pepper | 7UP |
| Plastic drinks bottle | Ribena | – | Volvic |
| Cardboard box | – | – | Twinings |
| Glass jar | Tesco jam, Kenco | – | Sharwood's |
| Unknown | McCoy's crisps | – | – |
| Unknown (test only) | – | – | olive-oil glass bottle, fish tin, Heinz beans tin |

## Public images (links)
The 671 public images listed in `metadata.csv` are **not** stored in this repository, because they belong to other authors. The notebook downloads them automatically from the Hugging Face copies below; the `original_file` column of `metadata.csv` names the exact image used.

| Dataset | Images used | Download used by the notebook | Original source | Licence |
|---|---|---|---|---|
| Garbage Classification (12 classes), Mostafa Mohamed | 355 | [huggingface.co/datasets/UdaraChamidu/Garbage-Classification-with-12-classes](https://huggingface.co/datasets/UdaraChamidu/Garbage-Classification-with-12-classes) | [kaggle.com/datasets/mostafaabla/garbage-classification](https://www.kaggle.com/datasets/mostafaabla/garbage-classification) | ODbL (database); images © original owners |
| RealWaste, Single, Iranmanesh and Raad (2023) | 316 | [huggingface.co/datasets/shahzaibvohra/realwaste](https://huggingface.co/datasets/shahzaibvohra/realwaste) | [UCI Machine Learning Repository, dataset 908](https://archive.ics.uci.edu/dataset/908/realwaste) · DOI [10.24432/C5SS4G](https://doi.org/10.24432/C5SS4G) | CC BY 4.0 |

To view or download the public images yourself, open the links above. To rebuild exactly the subset used in this project, run the dataset section of the notebook.

## Licence
Own photographs © the author, shared for assessment and educational use.
