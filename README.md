i'm a systems design engineering student at waterloo, exploring and hacking on whatever interests me.

**projects:**

- [stutter](https://github.com/Leo-Zh9/stutter) (distributed systems and agent reliability): replays service traffic with injected retries, reorders and crashes, then diffs the database. on a fixed stripe webhook workload, a blind hunt over 3 open-source apps found 7 distinct root causes in 2 of them.
- [quantization benchmark](https://github.com/Leo-Zh9/quantization-benchmark) (llm evaluation and inference): what gguf quantization costs in task accuracy, memory and speed. 35,088 graded outcomes across 68 configurations; none of the cheap predictors i tested can replace running the tasks yet.
- [chirp](https://github.com/Leo-Zh9/insect-chirp-investigation) (machine learning research): species and air temperature from insect song. on 22 recordists it never heard: 60.7% top-1 over 174 species and 3.85 °C temperature error (4.66 °C for a chirp-rate formula given the species), though the estimate barely follows temperature within a species.
- [compair](https://github.com/Leo-Zh9/compair) (engineering automation and 3d computing): shows what changed between two versions of a cad file, in the browser or on a pull request. after 5% of the plates in a generated assembly of 1,249 part occurrences were reshaped, incremental analysis took 1.4 s instead of 10.5 s, with the same results as a full run.
- [lexicon](https://github.com/Leo-Zh9/lexicon) (ai-assisted data quality): llm-drafted translations with deterministic checks that block broken exports. in releases of 24 open-source qt apps, its validator found over 3,800 translated strings that show raw placeholders, lose values or fall back to english.
