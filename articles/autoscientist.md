---
title: "AutoScientist: Automating the Science of Model Training"
authors: ["Adaption Research Staff"]
organization: "Adaption"
date: "2026-05-13"
canonical_url: "https://adaptionlabs.ai/blog/autoscientist"
---

# AutoScientist: Automating the Science of Model Training

By Adaption Research Staff · May 13, 2026 · 3min read

Source: https://adaptionlabs.ai/blog/autoscientist

> **Executive Summary:** Adaption introduces **AutoScientist**, a self-improving system that automates the full model training and alignment research loop by co-optimizing data and training recipes in lockstep. Across dataset sizes from 5k to 100k and 8 verticals on Together AI fine-tuning models, AutoScientist outperformed human-configured training by in-house AI research staff by an average of **35%**, lifting aggregate win rates from **48% to 64%**.

Less than a thousand people in the world know how to shape a frontier model. They sit inside a handful of labs, working on proprietary systems. Everyone else has been relegated to prompt engineering, contorting requests to fit models built for the average use case.

At Adaption, we believe that should change. Intelligence should not arrive preconfigured, and building AI shouldn’t require a PhD.

Model training and reinforcement learning are among the most powerful ways to shape a model, and among the hardest to get right outside a frontier lab. Most attempts fail for the same reasons: catastrophic forgetting that erodes general knowledge, overfitting on small or low-quality datasets, and conflicting training signals that fail to teach new behaviors. The techniques that work are passed researcher-to-researcher, rarely written down. The result is a world where a small group of experts defines what AI can and cannot do, while everyone else is left on the sidelines.

Today we’re introducing AutoScientist, a system that self-improves and automates the full research loop behind model training and alignment.

## AutoScientist: An Important Cornerstone of Automating AI R&D

**Summary:** AutoScientist pairs with [Adaptive Data](https://www.adaptionlabs.ai/adaptive-data) to co-optimize training data and model recipes end-to-end—helping developers, non-technical builders, ML engineers, and enterprises go from idea to an owned, adapted model without managing manual hyperparameter sweeps.

AutoScientist co-optimizes your data and model training recipes automatically, self-improving across both until quality converges on your objective.

Where [Adaptive Data](https://www.adaptionlabs.ai/adaptive-data) shaped the inputs, AutoScientist shapes the model, running the full research loop end-to-end so you walk away with models adapted to your goal. The loop runs itself: data and recipes are co-optimized in lockstep, iterating until the model converges on the behavior you described.

For developers, that means going from idea to an owned, adapted model in an afternoon, not weeks. For non-technical builders, it opens a door that has historically been closed: the ability to shape and train a model, not just prompt one. An ML engineer who knows they need fine-tuning (domain language, structured output formats, latency/cost from a smaller model), but doesn't have time to babysit sweeps. Enterprises that want to offset inference bills depending on proprietary models. It unlocks proprietary data and makes it visible to AI. AutoScientist unlocks AI systems that are easier to develop, easier to evaluate, and easier to evolve as goals change and new inputs emerge.

![AutoScientist: An Important Cornerstone of Automating AI R&D](https://cdn.sanity.io/images/5fn3so8t/production/d0eac376d1523707fcc0d42893fd6b38e7ce7858-1920x915.png)

*Figure 1. AutoScientist outperforms the original model performance, with sizable gains across different dataset sizes (ranging from 5k-100k), model architectures offered by Together AI for fine-tuning and verticals. The average performance across all runs is notable for showing consistent gains against the base model irrespective of domain. Win rates are computed on in-house domain-specialized evaluations for each vertical.*

## From Adaptive Data to Adaptive Systems

**Summary:** Using the same model type, domain, and dataset size information given to human AI researchers—plus limited historical runs—AutoScientist outperformed human-configured training by an average of **35%** across all runs, lifting win rates from **48% to 64%** with consistent gains across all **8 tested verticals** (5k–100k datasets on Together AI).

As shown in figure 1, AutoScientist outperforms human-configured training by our in house AI research staff by an average of 35% across all runs. Research staff were allowed to set configurations based upon knowledge of model type, domain and dataset size. AutoScientist was given access to the same information and also allowed to self-improve based upon a limited number of historical runs. In aggregate, win rates improved from 48% to 64% when AutoScientist was used instead of the AI researcher recommendation.

We also find in figure 2 that AutoScientist is not sensitive or overfit to vertical. Most fine tuning runs fail in the real world, but AutoScientist produces predictable gains against the original model across all 8 verticals (we benchmark the average of runs across models hosted for fine-tuning by [Together AI](https://docs.together.ai/docs/fine-tuning-models)). This is exciting because it unlocks robust and reliable gains across many different types of tasks.

![From Adaptive Data to Adaptive Systems](https://cdn.sanity.io/images/5fn3so8t/production/a3dbb3ab2c53a7e5d6862c179ecd573d6d368e79-1920x1177.png)

*Figure 2. AutoScientist outperforms human-configured training, even when set by an AI researcher. We report average measure performance across verticals, dataset sizes (5k-100k) and model architectures offered by Together AI for fine-tuning.*

## The Way Forward

**Summary:** AutoScientist is Adaption's first step toward automating AI R&D—addressing reliability in long-horizon reasoning and laying the groundwork for future real-time adaptation techniques that don't require training at all.

AutoScientist is one of our first releases that aims to learn how to shape model behavior automatically. Long horizon reasoning is one of the hardest unsolved problems in AI, and it’s what holds models back from reliability on a lot of tasks they appear capable of. AutoScientist is the first step in automating research and development, starting with model training.

In the near future, we are working on learning techniques that enable real-time adaptation without requiring training at all.

## Model Ownership for Everyone

**Summary:** AutoScientist lets anyone—not just AI researchers—shape and refine the models they depend on, with a 30-day free access period at launch.

AutoScientist makes it possible for anyone, not just AI researchers, to shape and refine the AI they depend on. For the next 30 days, AutoScientist is free to use.

Intelligence should not be limited to those who already know how to build it.
