# Evolutionary Model Merging

Project for the Optimization for AI course: two MLPs trained on different classes are merged with one coefficient per
neuron, and the coefficients are optimized with GA, DE, PSO, CMA-ES, fitness sharing and NSGA-II.

## How to run

```bash
cd Optimization4AI/project2
pip install -r requirements.txt
jupyter notebook evolutionary_model_merging.ipynb
```

Then run all cells in order (Kernel → Restart & Run All).

- MNIST and Fashion-MNIST are downloaded from OpenML on the first run, so an internet connection is needed.
- Everything runs on CPU. The load_digits experiments take a few minutes; the MNIST sections take longer.
- All runs are seeded, so the results are reproducible (CMA-ES numbers can change slightly with the version of `cma`).
