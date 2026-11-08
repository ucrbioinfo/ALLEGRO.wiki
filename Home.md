# Prelude

ALLEGRO was developed to work with Python 3.10.0+ and the following Linux distros: ALT Linux 10+, RHEL 9+, Debian 11+, Fedora 34+, Mageia 8+, Photon OS 3.0 with updates, and Ubuntu 21.04+ –– It has only been tested on Ubuntu 22.04.5 LTS with Python 3.10 up to Python 3.14.3

ALLEGRO is available on [PyPI](https://pypi.org/project/allegro-bio/) – You may wish to create a virtual environment
```
conda create -n allegro python pip
conda activate allegro
```

Install ALLEGRO with the following, note that this may take a few minutes (to compile the dependencies for your machine)
```
pip install --no-user allegro-bio
```

and check it runs with `allegro --soundcheck`

Uninstall with
```
pip uninstall allegro-bio
```

# Conducting a Simple Experiment

After installing ALLEGRO, you may wish to download example data for a simple experiment. Head over to https://github.com/AmirUCR/allegro-data and pull the repo `git clone https://github.com/AmirUCR/allegro-data` – Then `cd allegro-data`

ALLEGRO comes with 50 out of the 2263 species used in its paper as example input. You may find the manifest file under [data/input/fifty_example_input_species.csv](https://github.com/AmirUCR/allegro-data/blob/master/data/input/fifty_example_input_species.csv) and the fasta files under [data/input/example_input](https://github.com/AmirUCR/allegro-data/blob/master/data/input/example_input). Note that these fasta files contain the orthologous genes for _LYS2_, _MET17_, _TRP1_, _URA3_, _FCY1_, _GAP1_, and _CAN1_ in _S. cerevisiae_ S288C as determined by [DIAMOND](https://github.com/bbuchfink/diamond/). Additionally, these fasta files have been modified to delimit intron/exon boundaries using the respective GFF files.

To conduct an experiment using the default settings in the [config.yaml](https://github.com/AmirUCR/allegro-data/blob/master/config.yaml) file, simply execute the following:

```bash
allegro
```

ALLEGRO will output the smallest guide library to target every record/gene in the 50 input files and place your library under `data/output/example_experiment/example_experiment_library.txt`. You may modify the name of the folder and experiment in the config file.

**Note**: All scripts used to produce the results and figures in the NAR paper are preserved in https://github.com/AmirUCR/allegro-experiments

---

Additionally, we provide all 2263 species and their CDS orthologous to _LYS2_, _TRP1_, _URA3_, _FCY1_, _GAP1_, and _CAN1_ (no _MET17_) under [data/input/cds/compressed_ortho_from_gff.zip](https://github.com/AmirUCR/allegro-data/blob/master/data/input/cds/compressed_ortho_from_gff.zip) and their manifest file at [fourdbs_input_species.csv](https://github.com/AmirUCR/allegro-data/blob/master/data/input/fourdbs_input_species.csv). To replicate the results in the paper, unzip the CDS files and configure ALLEGRO to use that directory and manifest accordingly. In `config.yaml`, set the `input_species_path_column` to `ortho_file_name`. If you would like to know how this data was acquired and processed, see the documentation at [FUGUE](https://github.com/ucrbioinfo/Fugue/blob/master).

# Interpreting the Output
Using the default configuration file, you will find five files under the output directory of your experiment. Four of these files begin with the name of your experiment, and one is the solver's log. Let's go over each of these:

1. `example_experiment_config_used.txt`
    - A copy of the config.yaml file used to conduct this experiment
2. `example_experiment_library.txt`
    - Contains your guide targets without the PAM
3. `example_experiment.csv`
    - Contains a detailed report about the guides in the library including their sequences with PAM, target files, target reference names, strands, positions, efficiency scores, and the target file paths
4. `example_experiment.txt`
    - Reports how many targets each guide in the library cuts
5. `solver_log.txt`
    - Reports the total number of guides discovered, the total number of genes/references (if track _E_) or the total number of input files/species (if track _A_), cut multiplicity, beta, and the LP and ILP non-zero values for each guide

---

Use the links in the footer below to navigate to the basic tutorial.