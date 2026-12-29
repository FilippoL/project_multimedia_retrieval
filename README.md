> Fork of [Olu93/project_multimedia_retrieval](https://github.com/Olu93/project_multimedia_retrieval), a team project by Olusanmi Hundogan, Filippo Maria Libardi and Christian Moll.

# Multimedia Retrieval System

Content-based retrieval of 3D shapes: load a mesh (`.off` or `.ply`) and get the most similar ones from a database, by default the Princeton Shape Benchmark. Meshes are normalised, described by scalar and histogram features, and ranked by a weighted distance.

A university project from late 2020, not maintained.

## Run

Not verified. Data, images and `.txt` files (including `requirements.txt`) are stored with Git LFS, so pull them first.

```bash
git clone https://github.com/FilippoL/project_multimedia_retrieval.git
cd project_multimedia_retrieval
git lfs pull

conda env create -f environment.yml
conda activate mmr_system_env
# or: pip install -r requirements.txt

python initialise.py   # sets the paths in the configuration
python gui_maker.py    # opens the query window
```

The databases for the Princeton dataset are included. In the window, select or drop a mesh, adjust the query parameters and run; the defaults are the best ones found in the evaluation.

## Using another dataset

`initialise.py` has a menu to change paths and to run normalisation and feature extraction on another set of meshes. Set a new database path first. Folders are searched recursively for `.off` and `.ply` files. Classification files (`*.cla`, as in PSB) are optional; without them every mesh is labelled `no_class`.

## Layout

- `normalizer.py`, `feature_extractor.py` - preprocessing and features
- `query_matcher.py`, `gui_maker.py` - matching and interface
- `evaluator.py`, `experiments/`, `figs/`, `stats/` - evaluation and plots
- `datasets/` - original and normalised meshes
- `structure.txt` - expected folder structure
