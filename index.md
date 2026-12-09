---
title: "Dynamical Similarity in Multitasking RNNs: Identifying Shared Motifs Across Task Periods"
abstract: |
  Biological networks exhibit remarkable flexibility, enabling efficient multitasking. This study investigates the role of dynamical motifs in facilitating this adaptability within recurrent neural networks (RNNs). Instead of focusing on geometric structures, we employ Dynamic Similarity Analysis (DSA) to reveal underlying dynamic patterns. applying DSA to the internal states of RNNs across 15 tasks, we identify the delayed response motif as particularly distinct, characterized by unique rotational properties. Our findings highlight DSA’s ability to uncover differences overlooked by geometric methods, offering deeper insights into the computational mechanisms underlying both biological and artificial intelligence systems.
summary: |
  Our research explored how artificial neural networks handle multiple tasks simultaneously. We focused on a recurrent neural network (RNN) trained to perform various tasks.

  A recent study showed that this RNN displayed shared patterns, or "motifs," when performing different tasks with similar task periods. We investigated whether these shared patterns also meant the network used similar underlying processes, or "dynamics," for these task periods. We wanted to see if, beyond the shape of the motifs, the dynamics of similar task periods were also similar.

  To investigate, we used a new tool called Dynamical Similarity Analysis (DSA), which compares the inner workings of different systems. We applied DSA to examine the RNN's activity during various tasks.

  By combining shared patterns in multi-tasking networks with DSA, we aimed to gain insights into how artificial neural networks organize and process information when juggling multiple tasks.
acknowledgements: |
  This work was supported by Neuromatch Academy through the Impact Scholars Program. We thank all members of our project group for their contributions, especially those involved in the early stages of the project.
---

:::{important} Reconstructed paper
This is a reconstruction of a paper originally published on Zenodo. It was converted to this platform without the authors' direct input, and its layout differs from the original. The version of record is at <https://zenodo.org/records/15126465>.
:::

# Introduction

Biological networks exhibit flexibility, enabling them to adapt and perform efficiently across a wide range of tasks. It has been shown in a multitasking recurrent neural network (RNN) that this flexibility might arise due to sharing and repurposing dynamical motifs such as fixed points and attractors across tasks with similar demands [@driscoll2024].

Dynamical motifs propose an essential syntax of computation, and can be useful in addressing ‘black-box’ interpretability problems in AI, as well as allow us to infer how biological networks accomplish flexibility across different tasks. Dynamical motifs are characterized by their spatial structure and position in state space. While the geometries of the fixed points are shared across different tasks, it’s crucial to study the surrounding dynamics.

Most methods used in neuroscience research such as representational similarity analysis [@kriegeskorte2008], singular vector canonical correlation analysis [@raghu2017], linear regression and pearson correlation [@schrimpf2018], centered kernel alignment [@kornblith2019], and procrustes analysis [@williams2022] rely solely on the geometric structure of the data to quantify similarity. While these approaches provide valuable insights into representational alignment, they do not capture the underlying dynamical mechanisms governing neural computations. A way to access the underlying dynamics is by using dynamic similarity analysis (DSA) on a multitasking network that repurposes dynamical motifs across tasks [@ostrow2024].

Dynamic Similarity Analysis (DSA) provides a quantitative measure of the similarity between two dynamical systems by comparing their underlying dynamics. This method capitalizes on the ability of high-dimensional embeddings to represent nonlinear systems within a globally linear framework. Central to this approach are Koopman Modes [@mezic2005], which serve as key features enabling this transformation and can be identified using Dynamic Mode Decomposition (DMD) [@brunton2016; @snyder2021]. The primary objective of DMD is to construct a finite approximation of the Koopman operator [@ostrow2024].

Once the systems are mapped into the Koopman Mode space, DSA employs a statistical shape analysis metric to compare their vector fields, effectively quantifying the degree of similarity in their dynamic behavior [@ostrow2024]. By leveraging this approach, DSA provides insights into the fundamental nature of algorithmic substrates and non-spatial features that may not be fully captured by traditional geometric methods.

# Methods

## Network Structure and Tasks

We utilized vanilla continuous-time recurrent neural networks (RNNs) trained on 15 cognitive tasks, as described by {cite:t}`driscoll2024` ([Figure 1A](#fig-dsa)). These tasks were categorized into five distinct subgroups based on correspondence to similar cognitive experimental tasks [@yang2019]:

- Decision-Making Tasks (5 tasks): These tasks consisted of sequential components, including context, stimulus 1, memory 1, stimulus 2, memory 2, and response. The specific tasks were labelled as delaydm1, delaydm2, contextdelaydm1, contextdelaydm2, and multidelaydm.
- Delay Match Tasks (4 tasks): These tasks followed a sequence of context, stimulus 1, memory 1, and either stimulus 2 or response. The tasks were labelled as dmsgo, dmsnogo, dmcgo, and dmcnogo.
- Reaction Time Tasks (2 tasks): These tasks included fixation, stimulus presentation, and a go/anti-go decision. The tasks were labelled as reactgo and reactanti.
- Memory Response Tasks (2 tasks): These tasks included context, stimulus 1, memory 1, and response. The tasks were labelled as delaygo and delayanti.
- Delay-Response Tasks (2 tasks): These tasks followed a sequence of context, stimulus 1, and response. The tasks were labelled as fdgo and fdanti.

## Analysis

For our analysis, we applied Dynamic Systems Analysis to the internal states of the trained networks during inference. The DSA algorithm enabled us to assess how network dynamics evolved in response to varying task contexts and inputs across different task periods.

## Hyperparameter Optimization

To optimize DSA performance, we performed a grid search over various delay values and ranks, evaluating reconstruction metrics from DMD-decomposed signals, including mean absolute error (MAE), mean absolute scaled error (MASE), mean squared error (MSE), coefficient of determination (R²), correlation coefficient, Akaike Information Criterion (AIC), and logMSE. While higher ranks generally improved reconstruction, increasing the number of delays slightly reduced performance, likely due to interactions between Hankel matrix construction and the delay embedding window size. Based on these findings, we selected the highest-ranked value (5) and an intermediate delay value (5) for the final DSA matrix.

## Clustering

We used the Ward minimization algorithm to sort rows and columns of the DSA matrix according to similarity, to ensure consistency with previous work [@driscoll2024]. This was implemented in Python using the function scipy.cluster.hierarchy.linkage with Euclidean metric and default threshold. This resulted in a dendrogram representing hierarchical distance of rows and columns in the variance matrix. For our analysis, we applied DSA to the internal states of the trained networks, for each task period during inference. The DSA algorithm allows us to evaluate how network dynamics evolve in response to varying task contexts and inputs (see [Figure 1A](#fig-dsa))

# Results

We performed DSA on the internal states of the RNN during each task period ([Figure 1A](#fig-dsa)). This analysis yielded a DSA matrix of all pairwise comparisons between task periods, which were further organized by the task periods of each individual motif. Applying Ward's hierarchical clustering algorithm to this matrix revealed that the DSA for the delayed response motif is more distinguished from all other motifs, with a difference in DSA value of 0.20 ([Figure 1B](#fig-dsa)).

:::{figure} figures/figure-1.png
:label: fig-dsa
:alt: (A) Inputs of the MemoryPro and MemoryAnti tasks feed a recurrent network; its internal states go through delay embedding and DMD (HAVOK) to give the dynamics matrices Ax and Ay. (B) Clustered DSA matrix of all task periods, with a dendrogram and a colour bar per motif; the delayed-response go periods form a separate bright block.
:::

The delayed response motif is characterized by a ring of marginally stable fixed points that rotate into output potent space to elicit nonzero values in the output units [@ostrow2024]. This motif often shares the same fixed points as the continuous memory motif but appears separately in the task period DSA matrix due to these points occupying a different subspace. Our results suggest that DSA is capable of distinguishing the rotational dynamics of this motif during the RNN's internal states during inference.

The other motifs identified in the original study include:

1. Pro stimulus: Results in a response to the initial stimulus, mapping it into the same response orientation.
2. Anti stimulus: Results in a response to the initial stimulus, mapping it into the opposite response orientation.
3. Stimulus categorization: Divides the initial continuous stimulus into categories based on the experimenter-chosen category boundary.
4. Stimulus integration: Integration of contextual information from different modalities.
5. Continuous memory: A ring of marginally stable fixed points holds the neural state in place following a stimulus period.
6. Category memory: Two-point attractors hold the neural state in place following a stimulus period.
7. Reaction-timed response: Stable fixed points in output potent space elicit nonzero values in the output units.

The key distinction between the delayed response motif and the other motifs lies in its unique rotational dynamics and the transition of fixed points from one subspace to another. While other motifs may involve stable fixed points (e.g., continuous memory, category memory) or direct mappings of stimuli to responses (e.g., pro stimulus, anti stimulus), the delayed response motif specifically involves a rotation of fixed points into the output potent space, which may account for its distinguishability in the DSA results.

It is important to note that we applied DSA to internal states rather than the principal component space used to characterize motifs in the original study. This methodological difference may affect the interpretation of our results. Future work is required to explore applying DSA within the principal component space, which could offer further insights into the algorithm’s ability to capture information about motifs.

# Discussion

This study aims to enhance our understanding of dynamical motifs in multitasking recurrent networks by analyzing their dynamics across different cognitive tasks. Building on previous literature, it employs Dynamic Similarity Analysis to identify differences that may not be readily captured by interpolation analysis, thereby revealing key dynamical motifs. For future work, we would like to compare the results obtained by Dynamic Similarity Analysis with other available methods. By focusing on the underlying dynamics, this research seeks to provide insights into the mechanisms enabling multitasking in the brain, with potential implications for both neuroscience and AI.

# Author contributions

R.M., S.Y.Y., and A.G. conceived of the study and developed the analyses. R.M., S.Y.Y., and A.G. analyzed the data. M.K. advised analyses. R.M., S.Y.Y., and A.G. wrote the manuscript, and all authors edited the manuscript.
