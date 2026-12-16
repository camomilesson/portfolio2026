---
title: "Dónde"
summary: "An image geolocation model combining StreetCLIP embeddings with geographically guided retrieval, evaluated on 1,816 street photographs from mainland Spain."
category: "Machine learning"
technologies: ["Python", "PyTorch", "StreetCLIP", "scikit-learn", "Next.js", "TypeScript", "Supabase"]
featured: true
order: 4.5
source: "https://github.com/camomilesson/masters-ml-hs/tree/main/project"
accent: "green"
visual: "Where in\nSpain?"
role: "Project design and development"
context: "Machine Learning · Harbour.Space · December 2026"
image: "/images/donde/worked-example.webp"
imageAlt: "A saved prediction showing a street photograph, five retrieved reference photos, and a map of the predicted and true locations in mainland Spain."
imageKind: "screenshot"
screenshots:
  - src: "/images/donde/worked-example.webp"
    alt: "A street photograph beside a map near Málaga, with five retrieved photos below and reference three selected as the predicted location."
    title: "A prediction you can inspect"
    caption: "A saved development example shows the query, five retrieved references, and the selected location. Its 36.5 km error describes this example, separate from the aggregate test result."
    width: 1014
    height: 1122
  - src: "/images/donde/experiment-history.webp"
    alt: "Development median errors across experiments, from 305.2 km for ResNet18 nearest-neighbor retrieval to 36.5 km for the final StreetCLIP-based pipeline."
    title: "Finding the useful improvements"
    caption: "The development history tracks changes to representation, geographic guidance, and reference coverage on the same 2,000 queries. These repeatedly used development scores compare complete pipelines."
    width: 1014
    height: 1122
  - src: "/images/donde/ranking.webp"
    alt: "A geographic ranking formula and illustrative slider show how area probabilities can promote a reference over the strongest visual match."
    title: "Guide retrieval without a hard cutoff"
    caption: "Soft geographic weighting combines visual similarity with predicted area probabilities. The slider illustrates the scoring rule; it does not change the deployed model."
    width: 1280
    height: 720
  - src: "/images/donde/medoid.webp"
    alt: "Five-stage model pipeline with Choose a location selected, explaining how the weighted medoid picks a retrieved reference location."
    title: "Choose a reference location"
    caption: "The final step selects the retrieved point with the lowest weighted distance to the five neighbors. It returns an existing reference location rather than averaging coordinates."
    width: 1014
    height: 1122
draft: false
---

## Where was this photograph taken?

Dónde is a visual geolocation project for mainland Spain. Given a street photograph, the model predicts coordinates using the image's pixels and a collection of geolocated reference photographs from **OSV-5M**.

For this Machine Learning course project at Harbour.Space, I explored which visual representations and prediction methods could turn a photograph into a useful location estimate. I directed the experiments, evaluation, and demonstration design, with AI-assisted implementation.

## Start with the representation

Early experiments used ResNet features with regression, nearest neighbors, and neural prediction heads. The largest improvement came from changing the image representation: with the one-nearest-neighbor rule held fixed, development median error fell from **305.2 km with ResNet18 to 89.9 km with StreetCLIP**.

The final system uses StreetCLIP's frozen pretrained vision encoder to turn each photograph into **768 image features**. I reused those weights rather than training a vision model from scratch. The comparison changes pretraining, architecture, and input resolution together, so it does not isolate a single cause for the improvement.

## Add geography to visual retrieval

Visual similarity alone can confuse places that look alike. Training coordinates define **60 geographic clusters**, and a logistic classifier learns to estimate their probabilities from image features.

An early approach restricted retrieval to the most likely areas. The final model uses **soft geographic weighting**: each reference receives a score combining cosine similarity with the log probability of its area. This guides retrieval while keeping references outside the favored areas eligible.

The model retrieves five photographs from **58,491 training references**. It then weights them by inverse cosine distance and selects their geographic medoid: the reference point with the smallest weighted distance to the others. The prediction is an actual reference location, which can be displayed alongside the retrieved photographs.

## Evaluate the final pipeline

On **1,816 official-test photographs from mainland Spain**, the frozen final model recorded **44.7 km median error**, **116.8 km mean error**, and **66.13% of predictions within 100 km**. The original hard-gate model recorded 99.7 km median error on the same photographs. This compares complete pipelines with different reference coverage.

Held-out image IDs and capture sequences were excluded from training, with at least a 1 km separation from training references. Preprocessing and geographic clusters were fitted on training data only.

The test set had already been evaluated for an earlier model, and a few images were later used in demonstrations. These are frozen-model results on a previously used test set. Repeated development selection, uneven geographic coverage, and unknown overlap with StreetCLIP's pretraining limit what the scores establish. Large errors remain, and the project does not establish performance outside mainland Spain.

## Bring the model into a live demonstration

I built a human-versus-AI classroom game to demonstrate the predictor. Students place map pins from their phones while the model processes the same photograph; the presenter reveals the locations, distance errors, and retrieved references.

**Next.js on Vercel and Supabase** coordinate the shared interface and game state. An outbound Python worker keeps the model loaded on my laptop and returns live predictions without receiving the photograph's true coordinates. This made the model usable in a short presentation while keeping inference on local hardware.

The repository contains the research notebook, experiment reports, predictor, and demonstration application. Running inference requires local model artifacts that are excluded from Git.
