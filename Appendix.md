This page discusses some of the hidden behaviors of ALLEGRO.

# Coda 1: The Behavior of Track _A_ and _E_
**Question**: If the same guide cuts in two or more places on the same gene, does that count twice or more to satisfy the multiplicity?  
**Answer**: In track _A_, the same guide does not double+ count toward the multiplicity. This is because each guide is assigned a **species** that it covers, rather than the genes it covers. For example, if you configure ALLEGRO with track _A_ multiplicity 10 to target each species 10 times, and it happens that a single guide exists that targets species A 10 times, you still need nine more guides for this species. In track _E_, a guide can double+ count for different genes, but not for the same gene.

**Question**: If the same guide cuts in two different genes in the same species, does that count as a cut in each gene for _E1_?  
**Answer**: The Track _E_ infographic has scissors with the same color for different genes. In track _E_, a guide can double-count for different genes, but not for the same gene. This is because each guide is assigned a **gene** that it covers, regardless of the number of times it cuts in that gene. For example, if a guide cuts gene A twice and gene B twice, and ALLEGRO is configured to use _E2_, this guide fulfills one cut in gene A and one cut in gene B. We still need at least one more guide for one cut in gene A and one cut in gene B. In short: Each guide may contribute to only one cut in a gene regardless of the number of times it actually shows up in that gene.

# Coda 2: Beta and ILP Relaxation
Here we assume `enable_solver_diagnostics` is enabled. There is a gap (integrality gap) between the smallest Beta that can solve the LP and the smallest Beta that can solve the ILP. Since LP and ILP are two different problems that assign different values to the variables, floats and integers vs. integers only, respectively, the smallest auto-found Beta for the LP may not be the smallest Beta for the ILP. Thus, ALLEGRO may have to go through 2 rounds of diagnostics to find the smallest Beta. Once to find the LP Beta, another time for the ILP. For example, the LP solver may find that the smallest Beta for a specific problem is 2000. However, in the ILP stage, we need to find the smallest Beta again because the ILP solver may not be able to solve the problem with 2000 guides.

Finding the smallest Beta in the ILP has a challenge. The ILP may NEVER finish. Therefore, it requires a set time limit, as defined in the config. If a given Beta is too small, two things may happen:

1. The ILP solver pronounces the problem infeasible
- This happens when Beta is too small compared to the number of guides, for example 1. This is easy to address: Simply remove the given Beta, resolve the problem using minimization, and set the new Beta to the new objective value which is the sum of all 1s for each variable. Doing this, we do not need to resolve with the new Beta. Simply take the solution library and report their scores. Done.

2. The ILP solver does not finish in the specified time
- This happens when Beta is smaller and too close to its first feasible value that would actually solve the problem. Here, we do not know whether the solver simply needs more time, or solving this problem with the given Beta is impossible. How much more time should we give the solver? An hour? A day? a week? What if we give it a year, and it still does not finish? The solver can get stuck this way. Simply, we do not know whether we need more time and how much, or that the problem is impossible to solve with the given Beta. A binary search, using whatever time limit given, cannot guarantee a smallest Beta in this case either. It may settle for too large of a Beta given too little time.

ALLEGRO behaves this way: If the ILP solver results in an unsolved state given a certain time limit, restart the search using 1.5x the time limit, and increase the given Beta by a small factor (0.01 incremented by 0.01 after each failed try). This guarantees that the solver will finish at some point. It can take a long time, but it will finish, granted the starting time isn't too short. Internally, we start diagnosing with a 2 minute limit if the given time in the config is shorter than that.

# Coda 3: ALLEGRO, Bowtie, and Re-Indexing Fasta Files
When `output_offtargets` is enabled, ALLEGRO calls on Bowtie to create indices for the background fasta file(s). Additionally, ALLEGRO records the last modified time of the background fasta files. The records of this time can be found under `data/cache/bowtie/index/{species_name}_genes_idx_last_modified_date.txt`. ALLEGRO calls on Bowtie to use the cached indices as long as the original fasta file has not been altered. If you edit an input fasta file (for example for testing purposes, or moving files around), ALLEGRO deletes the old index files (*.ebwt) and calls on Bowtie to regenerate them during the next run. The purpose of this behavior is to skip recreating indices on every run. However you would probably want these indices regenerated if your files changed.

For example, at one point, I moved a number of input files around from folder to folder. When I restarted ALLEGRO, this is the terminal output I had when off-target assessment was turned on:

<img width="500" alt="image" src="https://github.com/ucrbioinfo/allegro/assets/46543443/e094677d-77df-4cc3-aea2-b30f62c53dca">

Don't panic! These are not errors. Although it does spam your terminal...

# Coda 4: Your Experiment Name May Be Altered
ALLEGRO automatically sanitizes your `experiment_name` if it contains disallowed characters (e.g., /, \0, *, ?, ", <, >, |), begins with a single period, is only a single or two periods, and replaces whitespaces with underlines. If a directory for an experiment already exists and you begin another experiment with the same name, ALLEGERO appends an underline and the next available number to your experiment name. We never delete or overwrite your input or output folders.

# Coda 5: Experiment with Mismatches Looks Incorrect
When you enable preclustering (`preclustering: True`) so that guides with mismatches (controlled by `mismatches_allowed_after_seed_region: 1`, up to 3) toward the 5' distal to the PAM (controlled by `seed_region_is_n_upstream_of_pam: 12`) are clustered together, you will get an output that looks plain wrong at first. Here's an example:

Let's conduct an experiment with the provided species orthologs provided here [compressed_ortho_from_gff.zip](https://github.com/ucrbioinfo/allegro/blob/master/data/input/cds/compressed_ortho_from_gff.zip) (unzip them and leave them there)

and this [config](https://github.com/AmirUCR/allegro-experiments/blob/master/experiments/mm_example_config.yaml) file like so

```
$ python src/main.py --config experiments/mm_example_config.yaml
```

When done, you may inspect your output library under `data/output/a6_1mm_ot_library.txt` and note the number of guides. Next, create a Jupyter notebook `test.ipynb` under `data/output/a6_1mm_ot/` to inspect ALLEGRO's output like so:

```
import pandas as pd

df = pd.read_csv('a6_1mm_ot.csv')
# df # uncomment to inspect the output

df['sequence'].value_counts()
```

You may observe that the number of sequences shown here is not the same as the number of guides in the output. This looks wrong. However, note that the guides in `data/output/a6_1mm_ot_library.txt` are PAM-less. So, do the following:

```
df = pd.read_csv('a6_1mm_ot.csv')
# df # uncomment to inspect the output

df['pamless'] = df['sequence'].str[0:20]

df['pamless'].value_counts()
```

The numbers match now. Next, since you asked for Track A6, you would expect to target at least 6 hits per species. Let's check if that is correct:

```
df = pd.read_csv('a6_1mm_ot.csv')
# df # uncomment to inspect the output

df['target'].value_counts()
```

That seems to be incorrect. You may even see fewer species than you had input. Here is when ALLEGRO's output looks plain wrong. We expected at least 6 hits per species. However, notice that because we allowed 1 mismatch across all guides, there may be guides that cover a species with a mismatch but no exact hits. To test this hypothesis, let's open the generated off-targets file:

```
ot = pd.read_csv('targets.csv')
# ot # uncomment to inspect the output

ot['target_species'].value_counts()
```

You will observe that the species with the fewest hits has at least 6 targets, and the number of species matches the number of species that you input. This behavior is caused by allowing mismatches and causing off-targets to occur in your targets. This behavior is intended.


# Coda 6: My Favorite Guide is Missing When Using the uCRISPR Scorer
The uCRISPR scorer requires input strings of length 30. If your guide target of interest has fewer than 4 bases on the 5' side of the protospacer, or fewer than 3 bases after the PAM on the 3' side, it will be excluded. For example, the following guide will be picked up by ALLEGRO for uCRISPR scoring: AGCCGATGACCAGGTGAAGATTCGAGGTTT in which the 4 bases context, guide 20-mer, the PAM, and 3 bases context are as follows:
```
      AGCC      - GATGACCAGGTGAAGATTCG - AGG -       TTT
4 bases context -      guide 20-mer    - PAM - 3 bases context
```
If your guide of interest is missing the 4 or the 3 bases context, it will be excluded when configured with uCRISPR scorer. See here [for reference](https://bitbucket.org/valenlab/chopchop/src/a5638846852368ceb524241261fcfcf774942edf/uCRISPR/example/OntargetSite.dat#lines-1) where the PAM is AGG.

# Coda 7: Can I use ALLEGRO Just as a uCRISPR Scorer?
You can use ALLEGRO as a uCRISPR wrapper to just score your 30-mer (4 base context + guide + PAM + 3 base context) guides. Do the following:

1. Create a new .txt file under data/input (I am calling mine `8_guides.fna` -- the extension does not matter)
2. Populate this file with your guides separated by ">" like so:
```
>yarr_CAN1
AACCATTGGTACCGGTCTCTTCATTGGTAC
>yarr_TRP1
CAATCTCGACATTGTGCAGCTGCATGGCGA
>yarr_LYS2
AGCCGATGACCAGGTGAAGATTCGAGGTTT
>yarr_GAP1
ACGACATCTCCAGATGATTGCCATCGGAGG
>km_CAN1
GAAAGGCATGAACTTGGCCTTGAATGGGAG
>km_FCY1
CTTATCTCCATGTGATATGTGCACGGGTGC
>kp_CAN1
TGGATTTAGATACTGGAGAAACCCTGGGCC
>kp_FCY1 
CACTACACATATGGCAAGGGCTCAGGGTAG
```
3. Create a .csv file (call it `8_guides.csv`) and populate it like so:
```
species_name,file_name
8_guides,8_guides.fna
```
4. Configure ALLEGRO using the following settings:
```
experiment_name: 'just_scoring_guides'
input_species_path: 'data/input/8_guides.csv'
input_directory: 'data/input/'
input_species_path_column: 'file_name'
track: 'track_e'
multiplicity: 1
filter_by_gc: False
scorer: 'ucrispr'
```
Everything else is off by default.

5. Run `allegro`

6. Check your scored guides:

```
sequence               , target  , reference_name, orthologous_to, strand, start_position, score, path
ACACATATGGCAAGGGCTCAGGG, 8_guides, kp_FCY1       , N/A           , +     ,              4,  62.0, 8_guides.fna
ATTGGTACCGGTCTCTTCATTGG, 8_guides, yarr_CAN1     , N/A           , +     ,              4,  28.0, 8_guides.fna
CATCTCCAGATGATTGCCATCGG, 8_guides, yarr_GAP1     , N/A           , +     ,              4,  48.0, 8_guides.fna
CTCGACATTGTGCAGCTGCATGG, 8_guides, yarr_TRP1     , N/A           , +     ,              4,  55.0, 8_guides.fna
GATGACCAGGTGAAGATTCGAGG, 8_guides, yarr_LYS2     , N/A           , +     ,              4,  63.0, 8_guides.fna
GGCATGAACTTGGCCTTGAATGG, 8_guides, km_CAN1       , N/A           , +     ,              4,   4.0, 8_guides.fna
TCTCCATGTGATATGTGCACGGG, 8_guides, km_FCY1       , N/A           , +     ,              4,  92.0, 8_guides.fna
TTTAGATACTGGAGAAACCCTGG, 8_guides, kp_CAN1       , N/A           , +     ,              4,  27.0, 8_guides.fna

```

# Coda 7: The Redundancy Threshold Name Discrepancy
In the [ALLEGRO publication](https://academic.oup.com/nar/article/53/15/gkaf783/8237889), we mention a _redundancy threshold r_. This is the the same parameter as the `mp_threshold` in `config.yaml`. Initially, this parameter was called _mp threshold_, referring to the musical concept _Monophony_: "The simplest of musical textures, consisting of a melody, typically sung by a single singer or played by a single instrument player without accompanying harmony or chords." This parameter makes it so that when multiple guides have exactly the same targets, only one is kept, and others are discarded. We thought this term would confuse our readers, and gave it a more grounded name: _r_ for _redundancy_.

# Coda 8: Can I have exactly _multiplicity_ cuts per gene?

In gene essentiality screens, it is often desirable to produce an exact number of cuts per gene.  When not using beta, ALLEGRO attempts to minimize the size of the library. For example, if you set _multiplicity_ to 2 per gene for track _E_, ALLEGRO will try to give you exactly 2 guides per gene. However, you may end up with more guides for some genes. Since track _E_ defines "**at least** _multiplicity_ cuts per gene", why can't we enforce the multiplicity requirement? I explored this by applying the following patch:

```
// cpp/kirschtorte/ilp_approximators.cpp
const double upper_bound = require_exactly_m_cuts ? multiplicity : infinity;
// All species/genes must be covered by at least multiplicity guide(s) -- or enforced exact cuts
operations_research::MPConstraint *const constraint = solver->MakeRowConstraint(multiplicity, upper_bound);
```

What happened was that for a specific set of species and genes (using the orthologous dataset from the 50 with delimiters):
```
species_name,file_name
fusarium_oxysporum,fusarium_oxysporum_cds.fna
trichophyton_rubrum,trichophyton_rubrum_cds.fna
rhizoctonia_solani,rhizoctonia_solani_cds.fna
zymoseptoria_tritici,zymoseptoria_tritici_cds.fna
aspergillus_fumigatus,aspergillus_fumigatus_cds.fna
aspergillus_niger,aspergillus_niger_cds.fna
verticillium_dahliae,verticillium_dahliae_cds.fna
histoplasma_capsulatum,histoplasma_capsulatum_cds.fna
```

the problem became infeasible. Specifically, for _rhizoctonia_solani_, gene _MET17_ was being targeted 3 times under enforced multiplicity = 2. It turns out that if we want all other species to be targeted exactly 2 times for each of their genes, there are not enough unique guides for _rhizoctonia_solani_ gene _MET17_ to be targeted only 2 times — forcing 3 cuts on this gene and rendering the problem infeasible. The current version of ALLEGRO does not include an option for enforced multiplicity, because by default the objective is _to avoid selecting redundant guides where possible while maintaining feasibility._ Enforcing exact multiplicity risks producing a hard error with no fallback.

A single guide can target multiple genes across multiple species simultaneously: that's core to how ALLEGRO works. So when the solver selects a guide to satisfy the cuts >= 2 constraint for some *other* gene in some other species, that same guide may also target *MET17* in *rhizoctonia_solani* as a side effect.

If enough such incidentally-overlapping guides get selected, *MET17*'s coverage gets pushed to 3, not because the solver *wants* 3 cuts there, but because those guides were necessary elsewhere. Now the upper bound constraint cuts <= 2 is violated, and since those other guides can't be dropped without breaking other genes' lower bounds, you get a contradiction.

In other words:

* The at-least version is always feasible; extra coverage is fine
* The exactly version can be infeasible because guide selection is globally coupled; you can't always locally control per-gene counts without conflicting with the rest of the solution

So the conclusion holds: enforced exact multiplicity is fundamentally at odds with the structure of the ILP when guides overlap across genes.

---

Congratulations, and thank you for reading so far and so much. You are now an expert in ALLEGRO!