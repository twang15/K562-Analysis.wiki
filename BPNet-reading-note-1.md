### [BPNet paper](https://www.nature.com/articles/s41588-021-00782-6)
1. **Enhancers** are non-coding DNA sequences, which when they are bound by specific
proteins increase the level of gene transcription. Enhancers activate unique
gene expression patterns within cells of different types or under different
conditions. Enhancers are key contributors to gene regulation, and causative
variants that affect quantitative traits in humans and mice have been located
in enhancer regions.
2. **cis-regulatory element**: [A noncoding DNA sequence in or near a gene required for proper spatiotemporal expression of that gene, often containing binding sites for transcription factors. Often used interchangeably with enhancer.](https://www.nature.com/scitable/definition/cis-regulatory-element-cis-regulatory-element-75/)
3. somatic mutation: In multicellular organisms, mutations can be classed as either somatic or germ-line:
* Somatic mutations – occur in a single body cell and cannot be inherited (only tissues derived from mutated cell are affected)
* Germline mutations – occur in gametes and can be passed onto offspring (every cell in the entire organism will be affected)
* 知乎：https://www.zhihu.com/question/38765318

![somatic mutation](https://ib.bioninja.com.au/_Media/somatic-vs-germline_med.jpeg)

4. Cooperative TF binding: TF complex
* direct binding: TF binds directly to DNA
* indirect binding: TF binds another TF which binds DNA

### [Keynote: 02/2020, Deep Learning at Base-Resolution Reveals Motif Syntax](https://www.youtube.com/watch?v=3V04bjyYWBM)
1. Goal: learn predictive patterns from raw DNA sequences
* Output: Binary, Yes (1) / No (0), is TF bound?
* Input: 4*L matrix, each column is one-hot encoding for a nucleotide.

