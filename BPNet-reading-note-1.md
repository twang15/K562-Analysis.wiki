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
1. Goal: learn predictive patterns from raw DNA sequences to maximize accuracy across the whole genome
* Output: Binary, Yes (1) / No (0), is TF bound?
* Input: 4*L matrix, each column is one-hot encoding for a nucleotide.
* BPNet acts like a motif pattern detector, it scores the sequences based on the weights of neurons.

<img src=https://github.com/twang15/K562-Analysis/blob/fb837dabebd5531804daeb78708884e0bfbfab9a/BPNet-overview.png width="50%" height="50%">

2. Motivation
* Cons of traditional statistics-based peak calling methods: 
* * difficult to tell whether overlapping peaks are driven by the same or different sequence elements
* * different peak calling method often gives different answers
* * Instead, DNN-based approach takes raw sequence reads to produce 
3. Training:
* input: DNA sequence
* label: chip or chip-nexus raw count data
* note: the biggest gains in deep learning are not through architecture engineering, instead it is clever design of the loss function obeying the nature of the noise that you observe in your data.
* joint loss function: model total occupancy (total counts), **the best loss is the MSE of the log of the total counts**
* also **a multinomial loss **to capture the profile shape (how the reads are probabilistically distributed across positions on the profile) 
* **Multi-task learning** (MTL) is a subfield of machine learning in which multiple tasks are simultaneously learned by a shared model. Such approaches offer advantages like improved data efficiency, reduced overfitting through shared representations, and fast learning by leveraging auxiliary information.

4. [Multinomial distribution](https://en.wikipedia.org/wiki/Multinomial_distribution)
* [entropy calculation](https://stats.stackexchange.com/questions/207893/entropy-of-the-multinomial-distribution)
* [multinomial logit model](http://www.utstat.toronto.edu/~brunner/oldclass/312f12/lectures/312f12MultinomialLogit.pdf)
* [multinomial logit model in python](https://machinelearningmastery.com/multinomial-logistic-regression-with-python/)

5. Generalization: different chromosomes of the same cell type
* [AUPRC vs. AUROC](https://glassboxmedicine.com/2019/03/02/measuring-performance-auprc/)

<img src=https://github.com/twang15/K562-Analysis/blob/9d2e3ad48b6de4b3c70fb9aabe3ae701dd1116f5/TF-shape-and-total-count.png width="50%" height="50%">

TF footprint shape is largerly driven by TF-DNA contact with local sequence. **Hence, profile 'shapes' can be predicted extremely accurately by local sequence alone.** 
* what are profile shapes? Peak/valley?
* does TF shapes is a metric of relative TF binding strength?

Chromatin state + distal interactions contribute to total strength of measured local ChIP TF occupancy. Hence, total counts can be predicted only resonably well by local sequence alone.
* what is chromatin state?
* what is distal?
* what interactions do they have?
* is total strength of occupancy determined by total counts? is it an absolute metric of TF binding?


### [Interpretation: DeepLift](https://arxiv.org/abs/1704.02685)
1. Step 1: Take any DNA sequence as input and predict the profile
2. Step 2: take the predicted profile and back propagate it through the NN to get the contribution of each neuron in each layer all the way back down to the input and get a contribution score for every uncleotide in the input sequence, telling you how much it contributes to that output.
3. A profile-wide importance score

### TF cooperativity
![TF-cooperativity-1.pdf](https://github.com/twang15/K562-Analysis/files/7022637/TF-cooperativity-1.pdf)
![TF-cooperativity-2.pdf](https://github.com/twang15/K562-Analysis/files/7022724/TF-cooperativity-2.pdf)
![summary.pdf](https://github.com/twang15/K562-Analysis/files/7022958/summary.pdf)
![caveat.pdf](https://github.com/twang15/K562-Analysis/files/7023021/caveat.pdf)
![kipio.pdf](https://github.com/twang15/K562-Analysis/files/7023076/kipio.pdf)