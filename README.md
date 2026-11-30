# SignBridge AI

**AI-powered Indian Sign Language (ISL) to English Translation**

SignBridge AI is an AI-powered sign-language translation and learning platform designed to reduce communication barriers between sign-language users and non-signers.

The project aims to translate continuous Indian Sign Language (ISL) video sequences into meaningful English sentences using Computer Vision, Deep Learning, and Natural Language Processing.

Unlike conventional sign recognition systems that identify isolated signs and convert them into individual words, SignBridge AI focuses on **sentence-level sign language translation**. It explores a gloss-free approach inspired by the research paper *ISLiM: A Compact End-to-End Sign Language Translation Framework*.

---

## 1. Project Objectives

The primary objective is to develop a system that can:

- Capture sign-language gestures through a camera or uploaded video.
- Extract meaningful spatial and temporal information from the signer.
- Understand sequences of signs rather than classifying gestures independently.
- Translate complete ISL video sequences into grammatically meaningful English sentences.
- Convert translated sentences into speech using Text-to-Speech technology.
- Provide a simple and accessible interface for communication.

### Core Vision

**Sign Language Video → Visual Feature Extraction → Temporal Understanding → English Sentence → Speech Output**

The long-term goal is to build a reliable and practical sign-language translation system that can handle natural signing rather than only a predefined collection of isolated gestures.

---

## 2. Proposed Approach

SignBridge AI will follow a **gloss-free Sign Language Translation (SLT)** approach inspired by ISLiM.

Traditional sign recognition systems often follow this process:

`Sign Video → Individual Sign Recognition → Gloss Sequence → Translation`

However, SignBridge AI will explore a direct translation approach:

`Sign Video → Visual Feature Extraction → Translation Model → English Sentence`

A gloss is a textual representation of an individual sign. Although gloss-based systems can be useful, they introduce an additional recognition stage.

The gloss-free approach attempts to learn the relationship between visual sign-language sequences and their corresponding spoken-language sentences without requiring an explicitly annotated gloss sequence.

This is particularly important because sign languages have their own grammatical structures, which may differ significantly from spoken languages.

---

## 3. Proposed System Architecture

The initial architecture is inspired by the ISLiM framework.

### A. Video Input

The system will accept sign-language video through:

- Live camera recording.
- Uploaded video clips.

For the initial version, the system will process a complete recorded utterance before generating its translation.

Real-time incremental translation may be explored in later development stages.

### B. Landmark Extraction

**Technologies:** OpenCV, MediaPipe Holistic, NumPy

MediaPipe Holistic will be used to extract important body and facial landmarks from video frames.

The proposed landmark representation contains:

| Component | Landmarks |
|---|---:|
| Left hand | 21 |
| Right hand | 21 |
| Upper-body pose | 6 |
| Face | 46 |
| **Total** | **94** |

Each landmark contains four values:

- X coordinate
- Y coordinate
- Z coordinate
- Visibility

This produces a feature vector of:

`94 × 4 = 376 features per frame`

Facial expressions and body posture are important because sign languages communicate information through more than hand movements alone.

### C. Temporal Feature Extraction

**Technology:** PyTorch

A sign-language sentence is not simply a collection of independent gestures. The order, duration, and movement between signs are important.

The proposed system will use:

- Temporal Convolutional Networks (TCN) to learn local motion patterns.
- Transformer Encoder layers to understand relationships across longer video sequences.

The initial architecture will explore a sequence length of 128 frames, following the ISLiM approach.

### D. Sentence Translation

**Technology:** T5-small

The visual encoder will be connected to a pretrained T5-small language model.

The model will learn to generate English sentences from the extracted visual features.

The proposed architecture is:

`Visual Features → TCN → Transformer Encoder → T5 Decoder → English Sentence`

The T5 decoder will require an adapted interface to receive the encoded visual representations rather than ordinary text tokens.

### E. Speech Generation

**Technology:** Text-to-Speech

The generated English sentence will be converted into speech.

This will allow non-signers to understand the translated message without needing to read the screen.

---

## 4. Dataset Strategy

**Primary dataset candidate: iSign**

The iSign dataset is a promising starting point because it contains Indian Sign Language video samples paired with English translations.

The research paper reports approximately 127,237 parallel ISL-English samples.

The dataset is relevant to this project because it provides sentence-level translation examples rather than only isolated gesture labels.

### Dataset considerations

Before adopting iSign, the following must be verified:

- Actual dataset availability and download access.
- License and permitted usage.
- Video and annotation formats.
- Training, validation, and testing splits.
- Availability of signer identity information.
- Quality and diversity of translations.

### Dataset limitations

The absence of signer IDs in the dataset analysis described by the research paper creates a challenge when evaluating generalization to completely unseen signers.

The dataset may also have:

- Long-tail vocabulary distribution.
- Regional ISL variation.
- Limited representation of certain signing styles.
- Differences in recording conditions.

These limitations will be considered during dataset analysis and model evaluation.

**Dataset selection and verification are part of the initial development phase.**

---

## 5. Technology Stack

| Area | Technologies |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Landmark Extraction | MediaPipe Holistic |
| Numerical Processing | NumPy |
| Data Processing | Pandas |
| Deep Learning | PyTorch |
| Temporal Modeling | TCN, Transformer |
| Language Generation | T5-small, Hugging Face Transformers |
| Speech Generation | Text-to-Speech |
| Backend | Django REST Framework |
| Frontend | React |
| Database | PostgreSQL |
| Version Control | Git and GitHub |

---

## 6. Development Roadmap

The project will be developed incrementally, with each stage validated before moving to the next.

### Phase 1 — Research and Dataset Preparation

- [ ] Study the ISLiM research paper and its architecture.
- [ ] Inspect the official ISLiM implementation.
- [ ] Verify iSign dataset access and licensing.
- [ ] Understand the dataset structure and annotations.
- [ ] Analyse the training, validation, and testing splits.
- [ ] Identify dataset quality and generalization limitations.

### Phase 2 — Video Processing and Landmark Extraction

- [ ] Understand video processing with OpenCV.
- [ ] Learn MediaPipe Holistic.
- [ ] Extract hand, face, and pose landmarks.
- [ ] Understand landmark normalization and preprocessing.
- [ ] Convert video clips into sequential feature representations.
- [ ] Validate the extracted landmark sequences.

### Phase 3 — Temporal Modeling

- [ ] Understand temporal feature extraction.
- [ ] Implement Temporal Convolutional Networks.
- [ ] Study Transformer Encoder architecture.
- [ ] Integrate temporal feature extraction and sequence modeling.
- [ ] Validate the encoder using the prepared dataset.

### Phase 4 — Sentence-Level Translation

- [ ] Understand encoder-decoder architectures.
- [ ] Study pretrained T5 models.
- [ ] Connect the visual encoder with the T5 decoder.
- [ ] Train or fine-tune the translation model.
- [ ] Generate English sentences from ISL video sequences.
- [ ] Evaluate translation quality.

### Phase 5 — Evaluation and Improvement

- [ ] Evaluate using BLEU and ROUGE metrics.
- [ ] Analyse translation errors and failure cases.
- [ ] Evaluate performance across different signing styles where data permits.
- [ ] Investigate unseen-signer generalization.
- [ ] Improve landmark extraction and temporal modeling.
- [ ] Measure inference latency and resource usage.
- [ ] Conduct human evaluation with appropriate ISL expertise.

### Phase 6 — Application Development

- [ ] Develop the Django REST Framework backend.
- [ ] Develop the React frontend.
- [ ] Integrate the trained translation model.
- [ ] Implement video upload and recording.
- [ ] Display generated English translations.
- [ ] Integrate Text-to-Speech.
- [ ] Test the complete application.

---

## 7. Model Evaluation

Model performance will not be judged by accuracy alone.

Since this is a sentence-generation task, evaluation will consider:

| Metric | Purpose |
|---|---|
| BLEU | Measures n-gram overlap between generated and reference translations. |
| ROUGE-L | Measures the longest common subsequence between generated and reference sentences. |
| Human Evaluation | Assesses meaning preservation, grammatical quality, and translation usefulness. |
| Inference Latency | Measures the time required to produce a translation. |
| Generalization | Investigates performance across different signers and signing conditions. |

Automatic metrics alone cannot guarantee that a generated sentence preserves the actual meaning of the signed message. Human evaluation will therefore be important.

---

## 8. Research Foundation

The proposed approach is inspired by:

**ISLiM: A Compact End-to-End Sign Language Translation Framework**

Authors: Shoaib Ahmed and Dipti Mishra.

The research explores a gloss-free sign-language translation architecture using:

- MediaPipe Holistic landmark extraction.
- Temporal Convolutional Networks.
- Transformer Encoder.
- Pretrained T5-small Decoder.

The paper provides a useful starting point for exploring compact, landmark-based sign-language translation.

However, its reported benchmark results should not be interpreted as a guarantee of real-world translation quality. Dataset limitations, signer diversity, regional variation, and the absence of human evaluation are important considerations for further development.

**Research paper:** ISLiM (2026)

**Official implementation:** https://github.com/ahmedshoaib/ISLiM

---

## 9. Project Scope

### Included

- Indian Sign Language (ISL) recognition and translation.
- Continuous video-sequence processing.
- Gloss-free sentence-level translation.
- Computer Vision and landmark extraction.
- Temporal Deep Learning.
- English text generation.
- Text-to-Speech output.
- Web application development.

### Not Included in the Initial Scope

- Text-to-Sign translation.
- Agentic AI and MCP integration.
- Real-time incremental translation as an initial requirement.
- Support for every sign language.
- Replacement of professional sign-language interpreters.

The initial focus is on building and validating a working ISL-to-English sentence translation pipeline.

---

## 10. Hardware and Development Environment

Development hardware:

- **Laptop:** Lenovo LOQ 15ARP9
- **Processor:** AMD Ryzen 5 7235HS
- **GPU:** NVIDIA RTX 3050 6GB VRAM
- **RAM:** 24GB

The project will initially prioritize efficient preprocessing, baseline reproduction, and smaller-scale experiments.

Full-scale model training may require cloud GPU resources depending on memory requirements and training configuration.

---

## 11. Current Project Status

<em>Research and architecture planning stage.</em>

The project is currently focused on understanding and validating the ISLiM-inspired architecture, inspecting its official implementation, and verifying the iSign dataset before beginning model development.

The implementation will proceed incrementally, with an emphasis on understanding the underlying technologies rather than simply integrating prebuilt models.

---

## 12. Project Goal

The ultimate goal of SignBridge AI is to move beyond isolated sign recognition and explore meaningful sentence-level translation of Indian Sign Language.

By combining Computer Vision, temporal modeling, and language generation, the project aims to develop a practical system that understands sign sequences in context and communicates their meaning through English text and speech.

**Building a bridge between sign language and spoken communication.**