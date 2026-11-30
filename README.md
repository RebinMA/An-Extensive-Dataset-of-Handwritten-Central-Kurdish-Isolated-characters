# An Extensive Dataset of Handwritten Central Kurdish Isolated Characters

[![Data in Brief](https://img.shields.io/badge/Paper-Data%20in%20Brief%202021-blue)](https://doi.org/10.1016/j.dib.2021.107479)
[![Mendeley Data](https://img.shields.io/badge/Mendeley%20Data-10.17632%2Ff8z9jts5nb-9D1620)](https://doi.org/10.17632/f8z9jts5nb)
[![Kaggle](https://img.shields.io/badge/Kaggle-dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/rebinma/central-kurdish-handwritten-characters)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

This is a public dataset of **40,826 images** of isolated **Central Kurdish (Sorani)** characters handwritten by **390 people**, organised into **35 classes**. It was created for research on offline Kurdish handwriting recognition, a language that previously had no public dataset of this kind. The collection process is described in [Data in Brief (2021)](https://doi.org/10.1016/j.dib.2021.107479).

| | |
|---|---|
| **Images** | 40,826 |
| **Classes** | 35 (one folder per character) |
| **Writers** | 390 |
| **Format** | JPEG, 460 × 460 px, RGB, dark ink on a white background |
| **Images per class** | 883 – 1,512 (median 1,134) |
| **Size** | ≈ 600 MB |
| **License** | [CC BY 4.0](LICENSE) |

---

## Contents

- [Download](#download)
- [Classes](#classes)
- [Folder structure and file names](#folder-structure-and-file-names)
- [How the data was collected](#how-the-data-was-collected)
- [Quick start](#quick-start)
- [Benchmark](#benchmark)
- [Known limitations](#known-limitations)
- [Citation](#citation)
- [License](#license)
- [Contact](#contact)

---

## Download

The images are **not stored in this Git repository**. Download them from either of these sources:

| Source | Link |
|---|---|
| **Mendeley Data** (official, versioned DOI) | https://doi.org/10.17632/f8z9jts5nb |
| **Kaggle** | https://www.kaggle.com/datasets/rebinma/central-kurdish-handwritten-characters |

This repository contains the documentation, a list of the classes ([`classes.csv`](classes.csv)) and one sample image per class ([`samples/`](samples)).

---

## Classes

One handwritten sample from each class:

<table>
  <tr>
    <td align="center"><img src="samples/01.jpg" width="80" alt="ئ"><br><b>ئ</b><br><code>01</code></td>
    <td align="center"><img src="samples/02.jpg" width="80" alt="ا"><br><b>ا</b><br><code>02</code></td>
    <td align="center"><img src="samples/03.jpg" width="80" alt="ب"><br><b>ب</b><br><code>03</code></td>
    <td align="center"><img src="samples/04.jpg" width="80" alt="پ"><br><b>پ</b><br><code>04</code></td>
    <td align="center"><img src="samples/05.jpg" width="80" alt="ت"><br><b>ت</b><br><code>05</code></td>
    <td align="center"><img src="samples/06.jpg" width="80" alt="ج"><br><b>ج</b><br><code>06</code></td>
    <td align="center"><img src="samples/07.jpg" width="80" alt="چ"><br><b>چ</b><br><code>07</code></td>
  </tr>
  <tr>
    <td align="center"><img src="samples/08.jpg" width="80" alt="ح"><br><b>ح</b><br><code>08</code></td>
    <td align="center"><img src="samples/09.jpg" width="80" alt="خ"><br><b>خ</b><br><code>09</code></td>
    <td align="center"><img src="samples/10.jpg" width="80" alt="د"><br><b>د</b><br><code>10</code></td>
    <td align="center"><img src="samples/11.jpg" width="80" alt="ر"><br><b>ر</b><br><code>11</code></td>
    <td align="center"><img src="samples/12.jpg" width="80" alt="ڕ"><br><b>ڕ</b><br><code>12</code></td>
    <td align="center"><img src="samples/13.jpg" width="80" alt="ز"><br><b>ز</b><br><code>13</code></td>
    <td align="center"><img src="samples/14.jpg" width="80" alt="ژ"><br><b>ژ</b><br><code>14</code></td>
  </tr>
  <tr>
    <td align="center"><img src="samples/15.jpg" width="80" alt="س"><br><b>س</b><br><code>15</code></td>
    <td align="center"><img src="samples/16.jpg" width="80" alt="ش"><br><b>ش</b><br><code>16</code></td>
    <td align="center"><img src="samples/17.jpg" width="80" alt="ع"><br><b>ع</b><br><code>17</code></td>
    <td align="center"><img src="samples/18.jpg" width="80" alt="غ"><br><b>غ</b><br><code>18</code></td>
    <td align="center"><img src="samples/19.jpg" width="80" alt="ف"><br><b>ف</b><br><code>19</code></td>
    <td align="center"><img src="samples/20.jpg" width="80" alt="ڤ"><br><b>ڤ</b><br><code>20</code></td>
    <td align="center"><img src="samples/21.jpg" width="80" alt="ق"><br><b>ق</b><br><code>21</code></td>
  </tr>
  <tr>
    <td align="center"><img src="samples/22.jpg" width="80" alt="ک"><br><b>ک</b><br><code>22</code></td>
    <td align="center"><img src="samples/23.jpg" width="80" alt="ك"><br><b>ك</b><br><code>23</code></td>
    <td align="center"><img src="samples/24.jpg" width="80" alt="گ"><br><b>گ</b><br><code>24</code></td>
    <td align="center"><img src="samples/25.jpg" width="80" alt="ل"><br><b>ل</b><br><code>25</code></td>
    <td align="center"><img src="samples/26.jpg" width="80" alt="ڵ"><br><b>ڵ</b><br><code>26</code></td>
    <td align="center"><img src="samples/27.jpg" width="80" alt="م"><br><b>م</b><br><code>27</code></td>
    <td align="center"><img src="samples/28.jpg" width="80" alt="ن"><br><b>ن</b><br><code>28</code></td>
  </tr>
  <tr>
    <td align="center"><img src="samples/29.jpg" width="80" alt="ھ"><br><b>ھ</b><br><code>29</code></td>
    <td align="center"><img src="samples/30.jpg" width="80" alt="ە"><br><b>ە</b><br><code>30</code></td>
    <td align="center"><img src="samples/31.jpg" width="80" alt="و"><br><b>و</b><br><code>31</code></td>
    <td align="center"><img src="samples/32.jpg" width="80" alt="ۆ"><br><b>ۆ</b><br><code>32</code></td>
    <td align="center"><img src="samples/33.jpg" width="80" alt="وو"><br><b>وو</b><br><code>33</code></td>
    <td align="center"><img src="samples/34.jpg" width="80" alt="ی"><br><b>ی</b><br><code>34</code></td>
    <td align="center"><img src="samples/35.jpg" width="80" alt="ێ"><br><b>ێ</b><br><code>35</code></td>
  </tr>
</table>

The full list, with Unicode code points and image counts, is in [`classes.csv`](classes.csv):

<details>
<summary><b>Show the class table</b></summary>

| Folder | Letter | Unicode | Unicode name | Images |
|:---:|:---:|---|---|---:|
| `01` | ئ | U+0626 | Yeh With Hamza Above | 1,134 |
| `02` | ا | U+0627 | Alef | 1,134 |
| `03` | ب | U+0628 | Beh | 1,134 |
| `04` | پ | U+067E | Peh | 1,008 |
| `05` | ت | U+062A | Teh | 1,134 |
| `06` | ج | U+062C | Jeem | 1,134 |
| `07` | چ | U+0686 | Tcheh | 1,260 |
| `08` | ح | U+062D | Hah | 1,260 |
| `09` | خ | U+062E | Khah | 1,134 |
| `10` | د | U+062F | Dal | 1,134 |
| `11` | ر | U+0631 | Reh | 1,134 |
| `12` | ڕ | U+0695 | Reh With Small V Below | 1,134 |
| `13` | ز | U+0632 | Zain | 1,512 |
| `14` | ژ | U+0698 | Jeh | 1,134 |
| `15` | س | U+0633 | Seen | 1,108 |
| `16` | ش | U+0634 | Sheen | 1,008 |
| `17` | ع | U+0639 | Ain | 1,260 |
| `18` | غ | U+063A | Ghain | 1,134 |
| `19` | ف | U+0641 | Feh | 1,134 |
| `20` | ڤ | U+06A4 | Veh | 1,134 |
| `21` | ق | U+0642 | Qaf | 1,260 |
| `22` | ک | U+06A9 | Keheh | 1,386 |
| `23` | ك | U+0643 | Kaf | 883 |
| `24` | گ | U+06AF | Gaf | 1,134 |
| `25` | ل | U+0644 | Lam | 1,134 |
| `26` | ڵ | U+06B5 | Lam With Small V | 1,134 |
| `27` | م | U+0645 | Meem | 1,386 |
| `28` | ن | U+0646 | Noon | 1,161 |
| `29` | ھ | U+06BE | Heh Doachashmee | 1,008 |
| `30` | ە | U+06D5 | Ae | 1,512 |
| `31` | و | U+0648 | Waw | 1,134 |
| `32` | ۆ | U+06C6 | Oe | 1,134 |
| `33` | وو | U+0648 U+0648 | Waw + Waw | 1,134 |
| `34` | ی | U+06CC | Farsi Yeh | 1,134 |
| `35` | ێ | U+06CE | Yeh With Small V | 1,134 |
| | | | **Total** | **40,826** |

</details>

> **Note:** Class `23` (**ك**, the Arabic-style kaf) is a second form of class `22` (**ک**), and handwritten samples of it look very similar to class `01` (**ئ**).

---

## Folder structure and file names

```
KHCR/
├── 01/
│   ├── 01_01_01.jpg
│   ├── 01_01_02.jpg
│   └── ...
├── 02/
├── ...
└── 35/
```

Each file is named **`<class>_<set>_<index>.jpg`**:

| Part | Meaning | Example (`06_03_42.jpg`) |
|---|---|---|
| `class` | Class folder (`01`–`35`), see [Classes](#classes) | `06` → **ج** |
| `set` | Collection set the form came from (`01`–`10`), see [below](#how-the-data-was-collected) | set `03` |
| `index` | Running number of the image within that class and set | image `42` |

A few file names do not follow this pattern exactly (for example `19 _01_17.jpg` has a space, and `13_08257.jpg` is missing an underscore). The folder name is always the correct label.

---

## How the data was collected

1. **Forms.** For each character we printed an A4 form with a **14 × 9 grid**. The printed character sits in the top-right cell and the other cells are left empty. Each form contains only one character, so volunteers always knew which character to write.
2. **Writers.** **390 volunteers** filled in the forms, each writing the character three times. Most of them were students at universities in Erbil (**Tishk International University**, **Salahaddin University** and the **University of Kurdistan Hewlêr**), along with academic staff of the Information Technology department at Tishk International University.
3. **Sets.** The forms were printed in **ten sets**, each with one form per character. Nine sets were planned at first. During pre-processing we found printing mistakes: for example, set 2 contained two forms for **چ** and none for **ج**. As a result, some characters had far fewer samples than others. A **tenth, complementary set** was then collected for the characters that were short of samples: ز ژ ش غ ڤ ق ک ل ن ی.
4. **Processing.** Each completed form was scanned, then split into cells and cropped with the same Photoshop macro, so that every image went through exactly the same processing.

---

## Quick start

After downloading and extracting the dataset into a folder called `KHCR/`:

**TensorFlow / Keras**

```python
import tensorflow as tf

train_ds, val_ds = tf.keras.utils.image_dataset_from_directory(
    "KHCR",
    validation_split=0.2,
    subset="both",
    seed=123,
    image_size=(180, 180),
    batch_size=32,
)
print(train_ds.class_names)  # ['01', '02', ..., '35']
```

**PyTorch / torchvision**

```python
from torchvision import datasets, transforms

dataset = datasets.ImageFolder(
    "KHCR",
    transform=transforms.Compose([transforms.Resize((180, 180)), transforms.ToTensor()]),
)
print(len(dataset), dataset.classes[:5])  # 40826 ['01', '02', '03', '04', '05']
```

**Map folder names to letters**

```python
import csv
with open("classes.csv", encoding="utf-8") as f:
    letters = {row["folder"]: row["letter"] for row in csv.DictReader(f)}
print(letters["06"])  # ج
```

---

## Benchmark

| Model | Test accuracy | Code |
|---|---|---|
| 7-block CNN (TensorFlow/Keras), 180 × 180 input | **96%** | [RebinMA/KHCR](https://github.com/RebinMA/KHCR) · [paper](https://doi.org/10.1016/j.gep.2022.119278) |

If you publish results on this dataset, feel free to open an issue so they can be added here.

---

## Known limitations

- **Class imbalance.** The number of images per class ranges from 883 (class `23`, **ك**) to 1,512 (classes `13` **ز** and `30` **ە**). If this matters for your task, use a stratified split or class weights.
- **Similar-looking classes.** **ئ** (`01`) and **ك** (`23`) are hard to tell apart when handwritten. Other pairs differ only by a small mark, for example **ر / ڕ**, **ل / ڵ**, **ی / ێ** and **و / ۆ**.
- **No official train/test split, and no writer IDs.** A random split may put samples from the same writer in both the training and the test set.
- **Irregular file names.** A few file names do not follow the naming pattern; see [above](#folder-structure-and-file-names).

---

## Citation

If you use this dataset, please cite the Data in Brief article:

> Rebin M. Ahmed, Tarik A. Rashid, Polla Fatah, Abeer Alsadoon, Seyedali Mirjalili (2021). *An extensive dataset of handwritten central Kurdish isolated characters.* **Data in Brief**, 107479. https://doi.org/10.1016/j.dib.2021.107479

and/or the dataset itself:

> Rebin M. Ahmed, Tarik A. Rashid, Polla Fattah (2020). *An extensive dataset of Handwritten Central Kurdish Isolated characters.* **Mendeley Data**. https://doi.org/10.17632/f8z9jts5nb

GitHub's **"Cite this repository"** button (from [`CITATION.cff`](CITATION.cff)) gives you the citation in BibTeX and APA format.

If you use the recognition model, please also cite [Ahmed et al., 2022, Gene Expression Patterns](https://doi.org/10.1016/j.gep.2022.119278).

---

## License

The dataset is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) license. You may share and adapt it for any purpose, including commercial use, as long as you give appropriate credit by citing the paper above.

## Contact

Rebin M. Ahmed: rebin.mahmed@gmail.com. Questions and suggestions are welcome through [GitHub issues](https://github.com/RebinMA/An-Extensive-Dataset-of-Handwritten-Central-Kurdish-Isolated-characters/issues).
