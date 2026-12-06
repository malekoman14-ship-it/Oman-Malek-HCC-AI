# Module 8 – Vision Transformers and Vision Language Models

**Student Name:** Oman Malek
**Course:** ITAI 1378 – Computer Vision and AI
**Module:** 08

## Overview

This module focuses on Vision Transformers (ViTs) and
Vision Language Models (VLMs). The objective is to
understand how AI processes images, answers visual
questions, generates descriptions, and interprets charts
using natural-language prompts.

## Learning Objectives

- Understand Vision Transformers and image patches.
- Explore Vision Language Model architecture.
- Perform visual question answering.
- Generate accessible image descriptions.
- Extract information from charts and documents.
- Identify hallucinations and model limitations.
- Evaluate AI reliability through deployment audits.

## Models Used

| Model | Parameters |
|---|---:|
| SmolVLM-500M-Instruct | 500 Million |
| SmolVLM-256M-Instruct | 256 Million |

The models were loaded using Hugging Face Transformers.

## Vision Transformer Experiment

I divided a 384 × 384 image into different patch sizes.

| Patch Size | Total Patches |
|---|---:|
| 48 × 48 | 64 |
| 96 × 96 | 16 |

Smaller patches preserve more local detail but require
more patch tokens and potentially more computation.

## Visual Question Answering

I tested the VLM using three levels of questions:

- Basic object identification.
- Detailed image description.
- Visual reasoning and interpretation.

The model successfully identified the cat and described
its appearance but struggled to justify its emotional
interpretation.

## One Model, Multiple Tasks

The same VLM performed different tasks by changing
the instructions provided through prompts.

- Image classification
- Object counting
- Image description
- Accessibility alt text
- Chart interpretation

## Chart Reading Results

| Metric | Result |
|---|---:|
| Total Questions | 4 |
| Correct Answers | 3 |
| Incorrect Answers | 1 |
| Accuracy | 75% |

The model correctly identified chart labels and values
but made an arithmetic error, answering 65 instead of 90.

## Hallucination Experiment

I tested the model using questions about objects and
details that did not exist in the images.

| Metric | Result |
|---|---:|
| Total Trap Questions | 4 |
| Correct Responses | 3 |
| Hallucinations | 1 |

The model invented warning sticker text that was not
present in the image, demonstrating the importance
of verifying AI-generated responses.

## Deployment Audit

**Scenario:** Education – Classroom Chart Interpretation

I created three synthetic charts and tested the model
using three different question phrasings per chart.

| Metric | Result |
|---|---:|
| Test Images | 3 |
| Total Questions | 9 |
| Correct Answers | 9 |
| Accuracy | 100% |

**Deployment Verdict:** Deploy with human review.

Although the model performed well on simple charts,
the limited test set does not establish reliability
for real-world deployment without supervision.

## Bonus Experiments

- Compared the 500M and 256M SmolVLM models.
- Extracted receipt information correctly (2/2).
- Tested small visual details using image patches.

The smaller model provided less descriptive detail
than the larger model.

## Tools and Technologies

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- SmolVLM
- Accelerate
- Pillow (PIL)
- Matplotlib

## How to Run

1. Open the notebook in Google Colab.
2. Enable GPU acceleration if available.
3. Install the required libraries.
4. Load the pretrained SmolVLM model.
5. Run all code cells in sequential order.
6. Review the model responses and audit results.

## Module Files

- L08_Malek_Oman_ITAI1378-2.ipynb
- README.md

## What I Learned

I learned how Vision Transformers process images
through patches and attention mechanisms.

I also gained practical experience with Vision Language
Models, prompt engineering, visual question answering,
chart interpretation, and hallucination detection.

This lab helped me understand that confident AI
responses are not always accurate and that human
verification is important.

## Future Improvements

- Test larger Vision Language Models.
- Evaluate more complex images and documents.
- Improve prompt engineering techniques.
- Expand the deployment audit dataset.
- Integrate VLMs into AI agent applications.

## Conclusion

Module 8 provided practical experience with Vision
Transformers and Vision Language Models. The experiments
demonstrated both the flexibility and limitations of
multimodal AI systems.

This module provides a foundation for developing AI
agents that perceive, reason, and act.
