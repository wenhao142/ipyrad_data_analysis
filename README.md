# ipyrad_data_analysis

Downstream population genomics and phylogenetics workflows for RAD-seq datasets assembled with [`ipyrad`](https://ipyrad.readthedocs.io/) (`.snps.hdf5`, `.phy`) and VCFtools `.012` genotype matrices.

## Notebooks Overview

| Notebook | Method / Tool | Key Input(s) | Key Settings | Output |
| :--- | :--- | :--- | :--- | :--- |
| `CK_PCA.ipynb` | PCA (`ipyrad.analysis.pca`) | `test.snps.hdf5` | `mincov=0.8`, `minmap=0.5`, `impute_method="sample"`, `seed=3333`, 5 populations / 25 samples | `CK_PCA.pdf` |
| `STRUCKTURE.ipynb` | Ancestry clustering (`ipyrad.analysis.structure`) | `test.snps.hdf5` | `K=1..20`, `nreps=3`, `mincov=18`, `burnin=5000`, `numreps=10000`, Evanno $\Delta K$ selection (`K=7`), CLUMPP aggregation | `CK_structure.pdf` |
| `CK_phylotree.ipynb` | Population tree & admixture (`ipyrad.analysis.treemix`) | `test.snps.hdf5` | `mincov=0.8`, likelihood scan for $m=0..10$ migration edges, multi-run grid at $m=2$ | `CK_treemix.pdf` |
| `RaxML.ipynb` | Maximum-likelihood phylogeny (`ipyrad.analysis.raxml`) | `test.phy` | `-f a`, `N=100` rapid bootstrap replicates, `T=24` threads, rooted on `CK18`, rendered with `toytree` | `CK_RAxML.pdf` |
| `snpmatrix.ipynb` | SNP genotype heatmap (`pandas`, `seaborn`) | `snp_matrix.012`, `.012.pos`, `.012.indv` | Genotype color scale `vmin=-1` to `vmax=2` | `CK_Snps_heatmap.png` |

## Requirements

- **Python packages**: `ipyrad`, `toytree`, `toyplot`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`
- **External CLI tools** (wrapped by `ipyrad.analysis`, installable via Conda/Bioconda):
  - `raxmlHPC` (RAxML)
  - `treemix`
  - `structure`
  - `clumpp`

```bash
conda create -n ipyrad-analysis -c conda-forge -c bioconda \
  ipyrad toytree toyplot pandas numpy matplotlib seaborn jupyter \
  raxml treemix structure clumpp
conda activate ipyrad-analysis
```

## Expected Inputs

Raw sequencing data and intermediate assemblies are not stored in this repository. Place your own outputs in a local folder before running:

1. **`*.snps.hdf5`**: SNP genotype database produced by `ipyrad` (used by `CK_PCA.ipynb`, `STRUCKTURE.ipynb`, and `CK_phylotree.ipynb`).
2. **`*.phy`**: PHYLIP sequence alignment produced by `ipyrad` (used by `RaxML.ipynb`).
3. **VCFtools `--012` outputs**: `snp_matrix.012`, `snp_matrix.012.pos`, and `snp_matrix.012.indv` (used by `snpmatrix.ipynb`).

## Usage

1. Clone this repository and activate the Conda environment:
   ```bash
   git clone https://github.com/wenhao142/ipyrad_data_analysis.git
   cd ipyrad_data_analysis
   jupyter lab
   ```
2. Update the hardcoded input file paths at the top of each notebook (`data`, `phyfile`, or `snp_matrix.012`).
3. Replace the example sample IDs and population mappings (`imap` in `CK_PCA.ipynb` / `CK_phylotree.ipynb`, `list1` and `k` in `STRUCKTURE.ipynb`, and the `wildcard` outgroup in `RaxML.ipynb`) with your own dataset definitions.
4. Run the notebooks top-to-bottom to generate the corresponding PDF/PNG figures.
