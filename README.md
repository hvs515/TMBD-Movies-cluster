# TMDB Movie Clustering

<a href="https://colab.research.google.com/github/hvs515/TMBD-Movies-cluster/blob/main/tmdb_movie_clustering.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Clusters 4,800 films from the TMDB 5000 dataset by plot, genre, country, language and a few numbers, to see which categories come out of the data. No target labels are used. The pipeline finds **52 clusters** and leaves 359 films (7.5%) unassigned.

Everything is in one notebook: [tmdb_movie_clustering.ipynb](tmdb_movie_clustering.ipynb).

![Map of the film clusters, with each cluster's number at its centre](images/clusters.png)

*Each dot is a film and each number marks the centre of a cluster. Colours repeat, so go by the numbers. The small, faint grey dots are the unassigned films.*

## How it works

```
TMDB CSVs → features → UMAP (20 dimensions) → HDBSCAN → clusters
                     → UMAP (2 dimensions)  → plots
```

**1. Features.** Each film becomes one row of 5,148 values:

| Feature | Encoding | Columns | Weight |
|---|---|---|---|
| Plot overview and keywords | TF-IDF, single words and word pairs | 5,000 | 2.0 |
| Genres | Multi-hot | 20 | 1.5 |
| Production countries | Multi-hot | 88 | 1.0 |
| Original language | One-hot | 37 | 1.0 |
| Year, rating, runtime | Min-max scaled | 3 | 1.0 |

**2. UMAP** reduces those 5,148 columns using cosine distance. It runs twice because the two jobs need different things: clustering uses 20 dimensions, which keep more structure, and the plots use 2.

**3. HDBSCAN** finds dense groups of at least 30 films. It doesn't need the number of clusters in advance, and it marks films that fit nowhere as noise instead of forcing them into a group.

## Results

The clusters mostly follow genre. That is partly built in, because genre is one of the inputs and is weighted above country and language. Some of the clearest ones:

| Cluster | Films | Top genres | Most-voted films |
|---|---|---|---|
| 0 | 89 | Documentary, Music, Family | Bowling for Columbine, Fahrenheit 9/11 |
| 6 | 70 | Crime, Drama, History | The Shawshank Redemption, The Godfather |
| 14 | 158 | Music, Drama, Comedy | Pitch Perfect, Les Misérables |
| 28 | 105 | Horror, Thriller | The Shining, The Conjuring |
| 34 | 82 | Western, Action, Drama | Django Unchained, The Lone Ranger |
| 35 | 151 | Drama, War, History | Inglourious Basterds, The Imitation Game |
| 36 | 51 | Animation, Family, Comedy | Inside Out, Monsters, Inc. |
| 42 | 77 | Science Fiction, Adventure, Action | The Avengers, Guardians of the Galaxy |

**What didn't appear:** the notebook set out to find film movements such as French New Wave, Korean Thriller, Italian Neorealism and Bollywood Masala. None of them became a cluster, and English is the most common language in all 52. The dataset explains most of this: 93.8% of the films are in English, against 70 in French, 19 in Hindi, 13 in Italian and 11 in Korean. A cluster needs at least 30 films, so the last three could never have formed one.

## Run it

1. Download `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` from [Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata).
2. Open the notebook in Colab with the badge above and run all cells.
3. Upload both files when asked.

The notebook also includes `find_movie_cluster("Inception")`, which looks up a film and lists the most-voted films in its cluster. It saves the plots as PNG files, the labelled films as `tmdb_clustered.csv` and a summary as `cluster_summary.csv`.

To run it locally, install `umap-learn hdbscan scikit-learn pandas matplotlib seaborn plotly`, put the two CSV files next to the notebook and skip the upload cell.

## Limitations

- **Release year has almost no effect.** One film has no release date, and its year is filled with 0 before scaling. That squeezes the real years, 1916 to 2017, into the range 0.95 to 1.00. Film movements belong to particular eras, so this matters here. Filling the gap with the median year would fix it.
- **Cluster quality isn't measured.** The clusters were judged by reading their genres and titles, not with a validity score such as DBCV or a stability check across seeds.
- **Cluster numbers can change.** The seed is fixed at 42 but the library versions aren't, so a new run may number or split the clusters differently.
