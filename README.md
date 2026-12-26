# StageMap

**In one dance, one dancer got two minutes in the center. Another got six seconds.** StageMap turns dance videos into maps and data to show who gets the center of the stage, and whether luck could explain it.

A project by Tanvi Kaur.

### [Open StageMap](https://tkaur10.github.io/stagemap/)

![Three dances drawn as ink, with time running down the page](images/ink-map.png)

Each drawing above is one whole dance. Time runs down the page, and each of the **50,269 dots** is one dancer at one moment. Bigger dots are closer to the audience.

## What the data shows

| Dance | Dancers | Length | Formations | Front-center time held by the top two | An even split | Random deals this uneven |
|---|---|---|---|---|---|---|
| June 2025 | 6 | 4:55 | 19 | **63%** | 33% | about 2 in 100 |
| October 2025 | 7 | 5:24 | 26 | **51%** | 29% | about 66 in 100 |
| July 2026 | 5 | 4:21 | 33 | **77%** | 40% | fewer than 1 in 1,000 |

- **In July 2026, two of five dancers held 77% of the front-center time.** Luck almost never gives a split that uneven.
- **October 2025 is different.** Its split is one that luck could easily give.
- **Being in front is not the same as being front-center.** In June 2025, S5 was in the front row 50% of the time but front-center only 10%.
- **The center could be shared.** Keeping every July formation but trading who stands where lifts the least-seen dancer, T3, from 3% to 26%.

**Front-center** means the middle third of the stage, in the half of the group closest to the audience. More than one dancer can be there at once.

## From the stage to a map

| The stage, seen from above | Then each dancer leaves a thread through time |
|---|---|
| ![Five dancers on stage and the same moment as a map](images/stage-to-map.png) | ![The dancers' paths as threads, blue when front-center](images/threads.png) |

Blue means front-center. The stage pictures are real moments from the videos, with every face blurred.

![A photo from each dance above a map of where the group stood](images/on-stage.png)

One moment from each dance, above a map of where the whole group stood. Darker blue means more time there.

## Who holds each part of the stage

![A 3D skyline of the July 2026 dance, colored by dancer](images/skyline.png)

July 2026. Each color is one dancer, and taller means more time was spent in that spot. The front edge is the audience.

<details>
<summary>See it as a flat map</summary>

![The same data as a flat map](images/territory.png)

The outline is front-center.

</details>

## Every dancer's share

![Front-center time and front-row time for all 18 dancers](images/front-center.png)

| Dance | Dancer | Front-center | Front row | If re-staged |
|---|---|---|---|---|
| June 2025 | S4 | 48% | 59% | 28% |
| | S3 | 45% | 56% | 25% |
| | S2 | 33% | 46% | 24% |
| | S6 | 11% | 24% | 23% |
| | S5 | 10% | 50% | 23% |
| | S1 | 1% | 23% | 26% |
| October 2025 | U5 | 65% | 66% | 28% |
| | U6 | 43% | 64% | 33% |
| | U7 | 42% | 65% | 34% |
| | U3 | 37% | 70% | 27% |
| | U1 | 25% | 70% | 33% |
| | U4 | under 1% | 30% | 29% |
| | U2 | 0% | 40% | 28% |
| July 2026 | T2 | 53% | 72% | 25% |
| | T4 | 46% | 71% | 26% |
| | T5 | 22% | 63% | 27% |
| | T1 | 6% | 43% | 25% |
| | T3 | 3% | 42% | 26% |

Codes come from starting places, left to right. They start over in each dance, so S4, U4 and T4 are not linked.

## Could it be luck?

![How often random dealing gives a split as uneven as the real one](images/luck.png)

For each dance, a computer dealt the same spots to the dancers at random 20,000 times. Blue bars are deals at least as uneven as the real dance.

In June and July, spots were dealt again every two formations. The October group kept only three arrangements, so its spots were dealt once per arrangement. That choice matters: dealing October's spots again at every formation would bring its result down to about 3 in 100.

## The same shapes, with the center shared

![One dancer's path as performed and after re-staging](images/before-after.png)

This is T3 in July 2026. Black is T3's path, and blue is T3 front-center. The audience sees the same shapes in both versions. Only the dancers in them change.

## Explore the page

**[tkaur10.github.io/stagemap](https://tkaur10.github.io/stagemap/)** works on a computer or a phone. There is nothing to install.

To use it without internet, download this repository (green **Code** button, then **Download ZIP**) and open `index.html`.

| Screen | What it does |
|---|---|
| Story | Scroll through a dance, guess the split, and turn the skyline |
| Watch | Play every formation, on stage and from above |
| Compare | All three dances side by side |
| Audit | One dance in detail, dancer by dancer |
| Re-staging | The same formations with the center shared |
| Method | How it was measured, how sure it is, and every placement |

## The data

All files are plain CSV and open in Excel, Google Sheets, Python or R.

| File | Rows | What is in it |
|---|---|---|
| [`positions.csv`](data/positions.csv) | 50,269 | Where each dancer was across the stage, ten times a second |
| [`placements.csv`](data/placements.csv) | 461 | Every dancer in every formation: column, front or back, and how it was measured |
| [`formations.csv`](data/formations.csv) | 78 | Start, end and length of each formation, and who was front-center |
| [`dancers.csv`](data/dancers.csv) | 18 | Totals for each dancer, with the lowest and highest result across 30 ways of drawing the zone |
| [`restaged.csv`](data/restaged.csv) | 461 | Who takes each spot in the re-staged version |
| [`luck.csv`](data/luck.csv) | 65 | Results of the 20,000 random deals for each dance |

<details>
<summary>What the columns mean</summary>

| Column | Meaning |
|---|---|
| `across_0_to_9` | Place across the stage. 0 is the audience's far left and 9 is the far right |
| `column_1_to_9` | The same, as one of nine equal columns |
| `front_or_back` | Which half of the group's depth the dancer stood in |
| `percent_of_formation_front_center` | Share of that formation spent front-center |
| `how_known` | Measured, judged by eye, or hidden behind another dancer |
| `one_line` | Yes if the whole group stood in one row |
| `front_center_dancers` | Dancers front-center for at least half of the formation |
| `lowest_in_30_settings`, `highest_in_30_settings` | How far the answer moves when the zone is made wider, narrower, shifted, deeper or shallower |
| `front_center_percent_from_group_middle` | The result if "center" means the middle of the group instead of the middle of the stage |
| `spot_held_by`, `restaged_to` | Who held the spot as performed, and who gets it in the re-staging |

</details>

**Check a result yourself:** in `positions.csv`, count a dancer's rows where `across_0_to_9` is from 3 to 6 and `placements.csv` says `front` for that formation. Divide by all of that dancer's rows. You should get the number in `dancers.csv`, give or take 0.1.

**Questions to try**
- Which two dancers are front-center together most often?
- Does the center change hands more near the start or the end of a dance?
- How would the split change if the center zone were wider?

## How it was measured

1. **Follow the dancers.** A computer reads the video ten times a second and follows each dancer by movement and costume, never by face.
2. **Steady the camera.** Every frame is lined up with the backdrop or with objects on the stage.
3. **Find left and right.** The stage is split into nine equal columns.
4. **Find front and back.** The clues are how low the feet are in the picture and how big a dancer looks, after allowing for height. July 2026 uses size only, because the camera was almost level with the stage.
5. **Group into formations.** Moments when dancers were changing places, or the view was blocked, are mostly left out.

## What it cannot tell you

- **Why** the formations look this way, or how well anyone danced. Height, experience and partner work can all decide a spot.
- **Small steps forward or back.** Front and back were measured once for each formation.
- **Exact places for hidden dancers.** In 17 of the 461 placements, a dancer was fully hidden and counted as back. Another 7 were judged by eye.
- **The October opening by computer alone.** For the first 8.5 seconds the dancers kneel, and the tracker lost some of them. Those places were checked in the video and set by hand.
- **Dance in general.** Three dances are too few to say what usually happens.

## Privacy

Dancers appear only as codes, never by name. Every face in the pictures is blurred, and so is the writing behind the dancers. The dancers' parents gave permission for them to be recorded and included in this project. The full videos are not shared.

## License

The code, data files and charts are under the [MIT License](LICENSE). Anyone can use them, as long as they keep the credit to Tanvi Kaur.

The photos of dancers are **not** included in that license. Please do not copy, edit or reuse them. See [LICENSE-PHOTOS.md](LICENSE-PHOTOS.md).
