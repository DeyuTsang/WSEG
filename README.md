# Within-Sample Evidence Graphs for Semi-Supervised Multi-View Classification With Retrieval-Free Inference

Official repository for **"Within-Sample Evidence Graphs for Semi-Supervised Multi-View Classification With Retrieval-Free Inference"** (**WSEG**).

**Authors:** Deyu Zeng, Junhao Cai, Wei Liu, Jiaheng Li, Xiaotong Luo, Dan Xiang\*, and Zongze Wu\*

> 📢 **Code & Datasets Release Notice:** The complete PyTorch source code, datasets, preprocessing scripts, and experimental instructions will be publicly released in this repository upon acceptance of our paper.
>
> **说明：** 本仓库对应的论文录用后，将会在此公开全部源代码、数据集与实验复现脚本。

## Conceptual Motivation

<p align="center">
  <img src="assets/fig1_motivation.png" width="66%" alt="Conceptual Motivation of WSEG">
</p>
<p align="center">
  <em>Fig. 1. Conceptual motivation of WSEG. (a) Conventional multi-view GNNs fuse views into a single node before inter-sample propagation, losing view addressability and requiring an $\mathcal{O}(N)$ test-time bank. (b) WSEG lifts each sample into $4V$ addressable View Tokens, routes nonnegative evidence via two-hop Evidence-GIN to a sole Dirichlet readout that separates confusable pairs ($A \neq B$) while placing degraded inputs ($\times$) in the high-vacuity core, and reuses the same interface for training-only SSL at $\mathcal{O}(1)$ inference.</em>
</p>

## Abstract

Multi-view data describe an object through heterogeneous visual, semantic, or structural descriptors that offer complementary cues yet frequently conflict or degrade unevenly across examples. Conventional semi-supervised multi-view graph models fuse all views into a single vector before inter-example propagation, losing view-level addressability and coupling online inference to a resident training bank. In this paper, we formulate each example as an independent within-sample evidence graph whose nodes are learned, view-indexed tokens mapped into nonnegative class-evidence space. A lightweight feature–evidence cosine router computes sample-adaptive continuous edge weights, guiding two hops of mass-preserving residual message passing toward a single graph-level Dirichlet readout. This addressable token interface naturally supports single-backbone semi-supervised learning combining cross-view consensus, feature-masked consistency, and offline training-pool soft targets regulated by a one-sided confidence gate that zeroes external guidance once model confidence reaches parity. At inference, predictions require only the query's views at constant memory and latency. Extensive experiments across eight benchmarks and four label budgets demonstrate top overall accuracy ranking, strong low-shot and missing-view gains, and interpretable multi-view evidence routing.

## Key Highlights

- **Within-Sample Evidence Graph Architecture**: Represents each multi-view example as $4V$ addressable View Tokens routed by a 37-parameter dual-cosine operator through two-hop mass-preserving Evidence-GIN propagation and a sole prior-once Dirichlet readout.
- **Single-Backbone SSL With Exact-Parity Retreat**: Unifies cross-view consensus, feature-masked consistency, and offline pool scaffolding on one shared backbone via a one-sided confidence gate that zeroes external supervision once model confidence reaches target parity.
- **Strictly $\mathcal{O}(1)$ Retrieval-Free Inference**: Eliminates test-time neighbor retrieval and $\mathcal{O}(N)$ training banks completely at deployment while matching bank-dependent graph models and excelling in scarce-label and degraded/missing-view regimes.
