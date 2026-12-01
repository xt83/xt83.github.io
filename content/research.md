---
title: "Research"
type: "page"
---

## Interpretable AI for Scientific Discovery

My research combines the flexibility of modern AI models with the inferential discipline of statistical modeling. AI models capture complex patterns that simpler models miss, while statistical models define clear targets of inference and quantify uncertainty. I bring these strengths together by building explicit statistical structure into flexible learning architectures, so that interpretability becomes a component of model design rather than an analysis performed after training. In my Bayesian deep learning framework for dynamic functional connectivity, neural networks capture how coordination between brain regions fluctuates during a scan, while a statistical decomposition and a hierarchical model provide formal inference on how each brain system relates to cognition. I extend this principle to graph neural network autoencoders that learn an explicit backbone shared by structural and functional connectivity, and to latent mediator models that estimate how a genetic exposure affects cognition through each person's brain network. With collaborators, I also develop neural models for Alzheimer's disease staging and progression, structure–function coupling, lifestyle interventions, and adaptive feature acquisition, moving AI models from pattern discovery to answering well-defined scientific questions.

<div class="paper-grid">
  <a class="paper-card" href="https://doi.org/10.1093/biomtc/ujag174" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/bstd.png" alt="Bayesian deep learning framework for dynamic functional connectivity" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Biometrics, 2026</span><span class="paper-title">A Bayesian deep learning framework for brain dynamic functional connectivity linked with cognition</span></div>
  </a>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/malm.png" alt="Latent network mediators learned from paired connectomes" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue is-pending">ICLR, under review</span><span class="paper-title">MALM: Learning latent network mediators from paired connectomes</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/normative.png" alt="Graph autoencoder linking structural and functional connectivity through a shared backbone" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue is-pending">In preparation</span><span class="paper-title">Normative modelling of the human structure–function connectome backbone across life span</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/elpac_trajectories.png" alt="Subtype-specific biomarker trajectories across disease stage" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">NeurIPS, 2026</span><span class="paper-title">ELPAC: Endpoint-anchored latent progression with stage-varying multimodal coordination</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/ossa.png" alt="Brain regions with structure–function coupling" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">NeurIPS, 2026</span><span class="paper-title">Orthogonal sparse subgraph alignment for structure–function coupling in brain networks</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/caliper.png" alt="Disease time trajectories for multimodal staging" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue is-pending">ICLR, under review</span><span class="paper-title">CALIPER: Multimodal disease staging and velocity estimation from clinical snapshots</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/lifestyle_vae.png" alt="Variational autoencoder for lifestyle interventions and Alzheimer's risk" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Imaging Neuroscience, 2026</span><span class="paper-title">Intervention on modifiable lifestyle and physiological factors via variational autoencoder reveals changes in functional connectivity–mediated risk for Alzheimer's disease</span></div>
  </div>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/cafa_ml.png" alt="Static versus dynamic feature acquisition for multi-label prediction" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue is-pending">In preparation</span><span class="paper-title">Data-efficient multi-label learning via adaptive feature acquisition</span></div>
  </div>
</div>

## Bayesian Methods and Inference

My research develops Bayesian methods for learning scientifically meaningful structure from complex, high-dimensional data, using carefully designed priors to guide estimation and identify informative patterns. Hierarchical priors enable information sharing across related components, while sparsity-inducing and shrinkage priors regularize weak signals and concentrate estimation on interpretable structures. With these tools, I link a genetic exposure, structural brain networks, and survival outcomes through mediating subnetworks, and I estimate genetic associations with network-valued brain phenotypes while accounting for sample relatedness and longitudinal dependence. A complementary direction develops Bayesian methods that account for heterogeneity and dependence across individuals, groups, and time. For clustered recurrent events with excess zeros and a terminal event, a latent susceptibility component, shared random effects, and Dirichlet process priors together capture who remains at risk, how outcomes cluster, and how frailty varies across clusters. With collaborators, I have also contributed to Bayesian latent space network models for brain–behavior linking and dementia, and to Bayesian hypergraph inference for disease risk pathways. I have released the open-source R packages BSGM, BNME, and BMZ-DP to implement these methods.

<div class="paper-grid">
  <a class="paper-card" href="https://doi.org/10.1093/biomtc/ujae132" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/pathway.png" alt="Mediating brain subnetworks between exposure and outcome" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Biometrics, 2024</span><span class="paper-title">Bayesian pathway analysis over brain network mediators for survival data</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1093/jrsssc/qlae003" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/recurrent.png" alt="Bayesian semiparametric model for clustered recurrent events" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">JRSS Series C, 2024</span><span class="paper-title">Bayesian semi-parametric inference for clustered recurrent events with zero inflation and a terminal event</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1093/biostatistics/kxae008" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/bnme.png" alt="Brain network connections associated with risk genetic variants" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Biostatistics, 2024</span><span class="paper-title">Bayesian mixed model inference for genetic association under related samples with brain network phenotype</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1002/sim.70069" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/blnr.png" alt="Genetic effects on longitudinal brain network modules" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Statistics in Medicine, 2025</span><span class="paper-title">Bayesian longitudinal network regression with application to brain connectome genetics</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1093/biomtc/ujag174" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/bstd.png" alt="Bayesian deep learning framework for dynamic functional connectivity" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Biometrics, 2026</span><span class="paper-title">A Bayesian deep learning framework for brain dynamic functional connectivity linked with cognition</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1038/s41592-025-02896-9" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/latentsna.png" alt="Latent space network analysis linking brain networks with behavior" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Nature Methods, 2026</span><span class="paper-title">Latent space-based network analysis for brain–behavior linking in neuroimaging</span></div>
  </a>
  <a class="paper-card" href="https://openreview.net/forum?id=vNfbqRzash" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/bhpi.png" alt="Bayesian hypergraph linking risk factors and diseases" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">ICML, 2026</span><span class="paper-title">Disentangling latent risk pathways via Bayesian hypergraph inference</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1002/alz.14266" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/sex_dementia.png" alt="Sex-specific changes in functional connectivity with dementia" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Alzheimer’s &amp; Dementia, 2024</span><span class="paper-title">Sex-specific topological structure associated with dementia via latent space estimation</span></div>
  </a>
</div>

## Applications in Neuroimaging and Biomedical Research

My scientific research uses neuroimaging to understand how brain organization connects genetic variation with cognition, development, and disease. Drawing on the Human Connectome Project, the UK Biobank, the Adolescent Brain Cognitive Development study, and the Alzheimer's Disease Neuroimaging Initiative, I study how persistent network structure and transient changes in coordination relate to cognition and behavior, how anatomical connections and functional activity share a common organization across the life span, and how genetic variation is associated with distributed connectivity patterns over repeated visits. In Alzheimer's disease, I investigate pathways connecting a genetic exposure, brain organization, and time to disease onset, together with sex-specific network topology associated with dementia and functional connectivity–mediated risk. More broadly, I use statistical and AI methods to understand disease progression and inform earlier, more individualized care, including an analysis of recurrent serious fall injuries and mortality in a pragmatic cluster-randomized trial among older adults.

<div class="paper-grid">
  <a class="paper-card" href="https://doi.org/10.1038/s41592-025-02896-9" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/latentsna.png" alt="Latent space network analysis linking brain networks with behavior" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Nature Methods, 2026</span><span class="paper-title">Latent space-based network analysis for brain–behavior linking in neuroimaging</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1162/imag.a.56" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/sbp.png" alt="Supervised brain parcellation from voxel-level functional imaging" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Imaging Neuroscience, 2025</span><span class="paper-title">Supervised brain node and network construction under voxel-level functional imaging</span></div>
  </a>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/normative.png" alt="Graph autoencoder linking structural and functional connectivity through a shared backbone" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue is-pending">In preparation</span><span class="paper-title">Normative modelling of the human structure–function connectome backbone across life span</span></div>
  </div>
  <a class="paper-card" href="https://doi.org/10.1002/sim.70069" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/blnr.png" alt="Genetic effects on longitudinal brain network modules" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Statistics in Medicine, 2025</span><span class="paper-title">Bayesian longitudinal network regression with application to brain connectome genetics</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1093/biomtc/ujae132" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/pathway.png" alt="Mediating brain subnetworks between exposure and outcome" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Biometrics, 2024</span><span class="paper-title">Bayesian pathway analysis over brain network mediators for survival data</span></div>
  </a>
  <a class="paper-card" href="https://doi.org/10.1002/alz.14266" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/sex_dementia.png" alt="Sex-specific changes in functional connectivity with dementia" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Alzheimer’s &amp; Dementia, 2024</span><span class="paper-title">Sex-specific topological structure associated with dementia via latent space estimation</span></div>
  </a>
  <div class="paper-card">
    <div class="paper-thumb"><img src="/img/research/cards/lifestyle_vae.png" alt="Variational autoencoder for lifestyle interventions and Alzheimer's risk" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">Imaging Neuroscience, 2026</span><span class="paper-title">Intervention on modifiable lifestyle and physiological factors via variational autoencoder reveals changes in functional connectivity–mediated risk for Alzheimer's disease</span></div>
  </div>
  <a class="paper-card" href="https://doi.org/10.1093/jrsssc/qlae003" target="_blank" rel="noopener noreferrer">
    <div class="paper-thumb"><img src="/img/research/cards/recurrent.png" alt="Bayesian semiparametric model for clustered recurrent events" loading="lazy"></div>
    <div class="paper-meta"><span class="paper-venue">JRSS Series C, 2024</span><span class="paper-title">Bayesian semi-parametric inference for clustered recurrent events with zero inflation and a terminal event</span></div>
  </a>
</div>
