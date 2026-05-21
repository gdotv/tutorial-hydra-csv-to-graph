# tutorial-hydra-csv-to-graph
Resources for gdotv's hydra tutorial on transformation from CSV files to Property and RDF graphs.

## Setup

The notebook depends on `hydra-python` 0.14.x. The recommended setup uses [pixi](https://pixi.sh):

```sh
pixi install
pixi run register-kernel
```

Then open `vet-clinic-pg-rdf.ipynb` and select the **Hydra RDF LPG** kernel.

## Notebook

Follow `vet-clinic-pg-rdf.ipynb` to run the tutorial end to end: CSV → property graph (GraphSON) → RDF + SHACL → SPARQL via Apache Jena Fuseki.

## Example output

The `pet-temp` directory contains the output of our runthrough.

## Notes on Hydra versions

This tutorial was prepared against Hydra 0.14.x and is pinned to that line for reproducibility. A few things have landed since that are worth knowing about for follow-on work:

- **Hydra 0.15** is now available.
- **`hydra-python` is on PyPI**, so `pip install hydra-python` works as an alternative to pixi/conda.
- **Hydra has a built-in SHACL coder** (`hydra.shacl.coder`), which can replace the hand-rolled SHACL serialization in this notebook for general use.

These are out of scope for the workshop but useful when adapting the notebook to your own data.
