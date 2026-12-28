i'm a systems design engineering student at waterloo, exploring and hacking on whatever interests me.

**projects:**

- [stutter](https://github.com/Leo-Zh9/stutter) (distributed systems and agent reliability): replays service traffic with injected retries, reorders and crashes, then diffs the database. on a fixed stripe webhook workload, a blind hunt over 3 open-source apps found 7 root causes in 2 of them.
- [quantization benchmark](https://github.com/Leo-Zh9/quantization-benchmark) (llm evaluation and inference): what gguf quantization costs in task accuracy, memory and speed. 35,088 graded outcomes across 68 configurations; none of my cheap damage predictors can replace running the tasks yet.
- [chirp](https://github.com/Leo-Zh9/insect-chirp-investigation) (machine learning research): species and air temperature from insect song. on 22 unseen recordists: 60.7% top-1 over 174 species and 3.85 °C temperature error (chirp-rate formula given the species: 4.66 °C), though it barely tracks temperature within a species.
- [compair](https://github.com/Leo-Zh9/compair) (engineering automation and 3d computing): shows what changed between two versions of a cad file, in the browser or on a pull request. in a benchmark on generated assemblies, incremental re-analysis took 1.4 s instead of 10.5 s of analysis time with no mismatches (1,249 part occurrences, 5% of plates reshaped).
- [lexicon](https://github.com/Leo-Zh9/lexicon) (ai-assisted data quality): llm-drafted translations with deterministic checks that block broken exports. its validator found over 3,800 translated strings in releases of 24 open-source qt apps that show raw placeholders, lose values or fall back to english.
