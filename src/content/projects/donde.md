---
title: "Dónde"
summary: "A machine learning model that predicts where street photos were taken in mainland Spain."
overview: "Dónde takes a street photo and predicts where it was taken. It uses StreetCLIP to find visually similar photos, then uses a geographic model to help choose among them. On 1,816 test photos from mainland Spain, it achieved a median location error of 44.7 km."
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

## How the model improved

For my Machine Learning project at Harbour.Space, I directed the experiments, evaluation, and demo design, with AI-assisted implementation. On the same development queries, switching from ResNet18 to StreetCLIP reduced the nearest-neighbor median error from **305.2 km to 89.9 km**.

The final model ranks **58,491 geolocated OSV-5M reference photos** by visual similarity and the estimated probability of their area. It takes the five best matches and predicts the location of the reference closest to the others by weighted geographic distance.

## What the test showed

The earlier hard-gate model had a median error of **99.7 km** on the same test photos. The final model also used more references, so the comparison captures the combined effect of several changes. Test images and capture sequences were held out of training, with a 1 km buffer around test locations. An earlier model had already been evaluated on these photos.

I demonstrated the predictor in a classroom game. Students guessed locations on their phones while the model ran on my laptop. The reveal showed both sets of guesses alongside the retrieved reference photos.
