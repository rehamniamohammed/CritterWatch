# CritterWatch

**An AI camera that finds and names wildlife**

Wildlife cameras record everything that moves, by day and by night. Someone still has to look through the footage to find out which animals came by. CritterWatch aims to do that looking automatically: it finds the animals in a photo and tells you which ones they are.

It is meant for gardens, woodland, nature reserves and other outdoor places. The goal is to run it on a Raspberry Pi 5 next to an IP camera, so that images can be processed locally.

> **Status: V01, the first version.** The models are trained and checked on a computer. The Raspberry Pi and the live camera are not connected yet.

## How it works

CritterWatch uses two models, one after the other.

```mermaid
flowchart LR
    A[Photo] --> B[MegaDetector V6<br>finds animals, people, vehicles]
    B -->|animal| C[Square cut-out<br>of the animal]
    C --> D[CritterWatch classifier<br>names the animal]
    B -->|person or vehicle| E[Reported as it is]
```

| Stage | Model | What it does | Trained here? |
|---|---|---|---|
| 1. Detect | [MegaDetector V6](https://microsoft.github.io/MegaDetector/), compact MIT-licensed version | Finds animals, people and vehicles | No, used as released |
| 2. Classify | MobileNetV3-Large | Names the animal in the cut-out | Yes |

**The 10 classes:** roe deer, fox, grey squirrel, badger, hedgehog, brown hare, dog, cat, rabbit and other animal.

## Results of V01

The classifier scores **79.6%**, averaged over the ten classes, on 5,090 validation photos. These photos come from camera places or uploaders that were not used in training.

| Animal | Photos checked | All | Day | Night |
|---|---:|---:|---:|---:|
| Roe deer | 1,253 | 76% | 83% | 69% |
| Fox | 455 | 90% | 91% | 89% |
| Grey squirrel | 270 | 85% | 89% | 59% |
| Badger | 442 | 79% | 93% | 73% |
| Hedgehog | 93 | 82% | - | 82% |
| Brown hare | 181 | 90% | 82% | 94% |
| Dog | 796 | 75% | 74% | 79% |
| Cat | 200 | 60% | 66% | 57% |
| Rabbit | 398 | 76% | 80% | 74% |
| Other animal | 1,002 | 83% | 93% | 54% |

"Night" means a black-and-white photo. Night photos taken with a white flash count as day.

**How to read these numbers**

- They are validation scores. The same photos were used to choose the best training round, so they may be slightly too high. A separate test set is kept for one final check.
- They only count photos in which MegaDetector found an animal. It found none in 10,752 of the 43,333 photos (25%). Some of those photos are really empty, and in others it missed the animal.

**Known weak spots**

- Cats are the hardest class.
- Most animals are harder to name at night. "Other animal" drops from 93% to 54%, and is then often called a hedgehog.
- For half of the grey squirrel photos, no animal was found.

## The photos

The dataset has **43,333 camera trap photos** from three open sources.

| Class | Photos | | Class | Photos |
|---|---:|---|---|---:|
| Roe deer | 6,167 | | Brown hare | 1,425 |
| Fox | 3,476 | | Dog | 6,516 |
| Grey squirrel | 3,535 | | Cat | 1,544 |
| Badger | 3,398 | | Rabbit | 4,405 |
| Hedgehog | 802 | | Other animal | 12,065 |

The photos are split by camera place or uploader into about 70% for training, 15% for validation and 15% for testing. All photos of one place stay in the same set, so the model cannot score well just by remembering a background.

**The photos are not stored in this repository.** See [Credits](#credits) for where they come from.

## Run the notebook

Everything is in [`critterwatch-v1.ipynb`](critterwatch-v1.ipynb), with an explanation before every code cell.

**You need**

- Python 3.11 or newer. An NVIDIA GPU is strongly recommended for the training.
- The photos, and two lists that describe them: `merged-dataset.csv` (LILA BC and MammalWeb) and `gbif-photos.csv` (GBIF).

**Steps**

1. Install the libraries:

   ```bash
   pip install sparrow-engine torch torchvision numpy pandas pillow matplotlib
   ```

2. Put the two lists next to the notebook.
3. The photos can stay in any folder. Make a file called `photo-folders.json` next to the notebook, with your own addresses:

   ```json
   {
     "LILA BC": "/full/path/to/images",
     "MammalWeb": "/another/path/to/photos",
     "GBIF": "/full/path/to/images"
   }
   ```

4. Run the cells from top to bottom. Cropping can take from half an hour to a few hours. If you stop it, the next run continues close to where it stopped.

**What the notebook does**

1. Sets up the libraries and settings
2. Loads the photo lists and finds the photos
3. Checks every photo
4. Cleans the data and saves the final dataset
5. Explores the dataset with tables, charts and sample photos
6. Splits it into training, validation and test sets
7. Cuts out the animals with MegaDetector
8. Trains the classifier
9. Shows the scores and the mistakes

## Credits

Thank you to everyone who collected, labelled and shared these photos.

| Source | Licence of the photos |
|---|---|
| [LILA BC](https://lila.science/datasets/): Caltech, NACTI, Felidae Fund, ENA24, UNSW Predators and WSU Lynx | CDLA-Permissive-1.0 |
| MammalWeb: Hsing et al. (2018), [Economical crowdsourcing for camera trap image classification](https://doi.org/10.1002/rse2.84), and the MammalWeb volunteers. [Data](https://osf.io/znm6k/) | CC BY-SA 4.0 |
| GBIF: the datasets below | CC BY 4.0 |

**GBIF datasets** (badgers and brown hares)

| Provider | Photos | Dataset |
|---|---:|---|
| Luxembourg Institute of Science and Technology | 828 | [10.15468/v2zchq](https://doi.org/10.15468/v2zchq) |
| Wageningen University | 777 | [10.15468/m9b3e4](https://doi.org/10.15468/m9b3e4) |
| Luxembourg Institute of Science and Technology | 350 | [10.15468/6upqee](https://doi.org/10.15468/6upqee) |
| SIAS and the National Museum of Natural History Luxembourg | 276 | [10.15468/v4bky9](https://doi.org/10.15468/v4bky9) |
| Research Institute for Nature and Forest (INBO) | 250 | [10.15468/suawqp](https://doi.org/10.15468/suawqp) |
| Research Institute for Nature and Forest (INBO) | 192 | [10.15468/4u3wm4](https://doi.org/10.15468/4u3wm4) |
| Research Institute for Nature and Forest (INBO) and partners | 22 | [10.15468/5tb6ze](https://doi.org/10.15468/5tb6ze) |
| Research Institute for Nature and Forest (INBO) | 14 | [10.15468/gn87d6](https://doi.org/10.15468/gn87d6) |

**Models:** [MegaDetector V6](https://microsoft.github.io/MegaDetector/model_zoo/) (`MDV6-mit-yolov9-c`, MIT licence) by Microsoft, and MobileNetV3-Large from torchvision, first trained on ImageNet.
