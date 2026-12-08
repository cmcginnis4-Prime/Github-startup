# W8 - AMF, Toon____ & Beyond

![Image from W8 - AMF, Toon____ & Beyond](https://app.milanote.com/media/p/images/1Xygha1MsYBj12/sE7/IMG_0375.png?w=800)

![Image from W8 - AMF, Toon____ & Beyond](https://app.milanote.com/media/p/images/1XALGe1kNQNC9c/aIl/Visual_Storytelling_with_AI.png?w=800)

![Image from W8 - AMF, Toon____ & Beyond](https://app.milanote.com/media/p/images/1XALJy1kNQNC9d/1KR/image.png)

Executive Briefing: AI-Driven Sequential Art & Story Visualization Frameworks

1. Executive Summary

Generative Artificial Intelligence has rapidly evolved from single-image synthesis to complex sequential art generation. A central bottleneck in visual storytelling—such as webcomics, graphic novels, and storyboards—is maintaining identity, artistic style, and precise spatial layout across multiple frames. Single-image generation methods frequently suffer from character identity drift, style inconsistency, photorealistic rendering bias, spatial entanglement, and slow generation latency.

This briefing document synthesizes key technical insights from two primary developments in sequential art generation:

1. **Commercial Application (toongether):**  The webcomics platform  **toongether**  migrated its image generation architecture from a multi-model stack (Stable Diffusion XL, ControlNet, IPAdapters) to Google's  **Gemini 2.5 Flash Image**  (code-named "Nano Banana"). This shift reduced latency from 20–30 seconds down to high-speed production capability, enabling a multi-stage pipeline for character reference creation, pose asset packs, and scene composition deployed in two weeks.

2. **Academic Innovation (DreamingComics):**  A research team from the Institute of Artificial Intelligence at the University of Central Florida introduced  **DreamingComics** , a layout-aware story visualization framework presented at CVPR 2026. Built upon a pretrained video Diffusion Transformer (DiT) backbone ( **HunyuanVideo-I2V**  with  **FramePack** ), DreamingComics introduces  **RegionalRoPE**  for spatial grounding, a  **masked condition loss**  to prevent identity bleeding, and a fine-tuned  **Qwen2.5-VL**  layout generator.

Key quantitative achievements of DreamingComics include a  **29.2% increase in character consistency**  (66.6 CIDS-cross score) and a  **36.2% increase in style similarity**  (53.6 CSD-cross score) compared to prior state-of-the-art methods, alongside an inference speed of 17 seconds for a  $1280 \\times 720$  image (over  $3\\times$  faster than DRA-Ctrl).

2. Industry Deployment: toongether & Gemini 2.5 Flash Image

The Challenge of Sequential Art at Scale

Creating webcomics requires strict visual coherence across panels. Characters must preserve recognizable facial features, body proportions, and attire under varying poses, lighting conditions, and expressions, while adhering to a unified artistic style.

Initially, toongether utilized an engineered stack comprising:

- Fine-tuned  **Stable Diffusion XL (SDXL)**

- **ControlNet**  for pose guidance

- **IPAdapters**  for style and identity transfer

_Bottlenecks of Legacy Architecture_

- **High Latency:**  Generating a single image panel took between 20 and 30 seconds, creating a severe bottleneck for interactive mobile creation.

- **Engineering Rigidity:**  Supporting new poses, character outfits, or drawing styles required extensive custom model training and manual intervention, restricting iteration speed.

Architectural Migration to Gemini 2.5 Flash Image

To simplify its infrastructure, toongether transitioned its core pipeline to  **Gemini 2.5 Flash Image**  (affectionately called "Nano Banana"), leveraging its advanced editing capabilities and instruction-following features to execute complex multi-step generation tasks. The transition took two weeks from prototype to full production deployment.

+-----------------------------------------------------------------------------------+

|                        toongether Multi-Stage Generation Pipeline                 |

+-----------------------------------------------------------------------------------+

| 1. Style Analysis &     | Analyzes reference characters from a curated list;      |

|    Reference Generation | generates a "neutral pose" reference for new characters.|

+-------------------------+---------------------------------------------------------+

| 2. Asset Packs &        | Uses grouped descriptions of desired poses combined     |

|    Pose Generation      | with instruction prompts and neutral reference images.  |

+-------------------------+---------------------------------------------------------+

| 3. Scene Composition    | Passes style reference images to infer correct artwork   |

|    & Backgrounds        | background aesthetics, creating cohesive panels.        |

+-----------------------------------------------------------------------------------+

 

Future Roadmap

toongether is expanding its pipeline using Gemini models to support complex multi-character panel interactions and incorporate a broader range of artistic drawing styles.

3. Academic Innovation: The DreamingComics Framework

Problem Statement & Architectural Foundations

Existing story visualization models often rely strictly on text prompts for spatial placement, leading to character overlap, incorrect appearances, or style degradation caused by photorealistic biases in base models. Furthermore, multi-agent frameworks treat layout planning and rendering as decoupled steps, while image-to-image methods struggle with multi-subject spatial control.

**DreamingComics**  addresses these challenges by internalizing narrative, identity, style, and spatial layout within a single generative framework.

+-----------------------------------------------------------------------------------+

|                             DreamingComics System Architecture                    |

+-----------------------------------------------------------------------------------+

| Script Text (T)  --> \[ LLM Layout Generator \] --> Panel (Di) & Box (BOXi,j) Layouts|

|                              |                                                    |

|                              v                                                    |

| Reference Images --> \[ Dream-Illustrator \] ----> Generated Comic Layout Panels    |

| (Subjects / Style)   (HunyuanVideo-I2V +        (Preserved Identity, Style,       |

|                       FramePack + RegionalRoPE)   and Precise Spatial Placement)  |

+-----------------------------------------------------------------------------------+

 

Key Technical Innovations

_1. FramePack as Next-Frame Predictor_

Rather than generating full video sequences or using U-Net architectures, Dream-Illustrator leverages the spatiotemporal priors of a video DiT backbone ( **HunyuanVideo-I2V**  compressed via  **FramePack** ). Reference images  $\\{F_1, F_2, ..., F_n\\}$  are provided at  $t=0$ , and the model generates a target frame  $X$  at a target timestep  $t' = 3$ . This strategy achieves high visual consistency while avoiding rigid copy-paste artifacts and maintaining a low computational overhead (17 seconds per  $1280 \\times 720$  frame).

_2. RegionalRoPE (Rotary Position Embedding)_

Standard 3D RoPE assigns starting coordinates  $(0,0)$  to all input reference frames, causing spatial entanglement and character identity collapse.  **RegionalRoPE**  establishes a deterministic mapping between each reference's RoPE indices and its designated target layout box  $\\text{BOX}\_i = w\_{\\text{start}}, h\_{\\text{start}}, w\_{\\text{end}}, h\_{\\text{end}}$ .

To preserve the aspect ratio of reference latents  $c_i \\in \\mathbb{R}^{h_i \\times w_i \\times d}$  within layout bounds  $(W\_{\\text{box}}, H\_{\\text{box}})$ , a scaling factor  $s$  is computed:  $$s = \\min\\left(\\frac{W\_{\\text{box}}}{w_i}, \\frac{H\_{\\text{box}}}{h_i}\\right)$$

Adjusted dimensions  $(W', H') = (s \\cdot w_i, s \\cdot h_i)$  are positioned with offsets:  $$w'_{\\text{start}} = w_{\\text{start}} + \\frac{W\_{\\text{box}} - W'}{2}, \\quad w'_{\\text{end}} = w'_{\\text{start}} + W'$$   $$h'_{\\text{start}} = h_{\\text{start}} + a(H\_{\\text{box}} - H'), \\quad h'_{\\text{end}} = h'_{\\text{start}} + H'$$   _(where_  _$a \\in 0, 1_$  _controls vertical alignment;_  _$a=0_$  _for top,_  _$a=0.5_$  _for center)._

Latent pixels  $(i, j)$  are mapped to RoPE coordinates:  $$(t', i', j') = \\left(0,\\; w'_{\\text{start}} + \\frac{W'}{w_i}i,\\; h'_{\\text{start}} + \\frac{H'}{h_i}j\\right)$$

_3. Masked Condition Loss_

To eliminate identity bleeding across bounded regions, a ReLU-based loss is applied to the Cross-Attention Map ( $\\text{CAM}$ ) at DiT layer 2 against a binary layout mask  $\\text{MASK}_i$ :  $$\\mathcal{L}_{\\text{mask}} = \\frac{1}{n_c} \\sum\_{i=1}^{n_c} \\text{ReLU}\\left(\\text{CAM}\_{c_i, \\text{block}\_2} - \\text{MASK}\_i\\right)$$

The overall training objective combines flow matching diffusion loss with the masked condition loss ( $\\lambda\_{\\text{mask}} = 0.05$ ):  $$\\mathcal{L} = \\mathcal{L}_{\\text{diff}} + \\lambda_{\\text{mask}} \\mathcal{L}\_{\\text{mask}}$$

_4. Fine-Tuned LLM Layout Generator_

To generate structured layouts directly from natural language scripts, a  **Qwen2.5-VL (7B)**  MLLM was fine-tuned using LoRA (rank 8,  $\\alpha=16$ , dropout=0.05, lr= $5\\times 10^{-4}$ ) on 25,000 annotated comic panels. The model outputs panel bounding boxes  $D_i$  and character boxes  $\\text{BOX}\_{i,j}$  represented as normalized coordinate tuples.

4. Dataset Engineering & Quantitative Evaluations

Data Pipeline Construction

Because public datasets lack paired reference-layout-script annotations, the researchers constructed specialized datasets:

- **Comic Layout Dataset:**  25,000 panel layouts compiled from  **COMICS** ,  **Manga109** , and  **PopManga** , annotated using the  **MagiV2**  panel detector and captioned via  **Qwen2.5-VL** .

- **Paired Subject Dataset:**  55,000 single-subject and 20,000 multi-subject paired images curated from  **OpenS2V-Nexus** ,  **Anime-Shooter** , and  **Subject200K**  (annotated with  **LISA**  segmentation masks). Quality filters applied  **TopIQ**  and  **TopIQ-Face**  thresholding.

Quantitative Benchmark Results

_Benchmark Comparison on ViStoryBench_

DreamingComics was evaluated on  **ViStoryBench**  against leading story visualization and image customization models.

Method,Base Model,CIDS Cross / Self  $\\uparrow$,CSD Cross / Self  $\\uparrow$

Copy-Paste Baseline,—,94.1 / 98.7,72.8 / 71.5

StoryDiffusion,SDXL,30.1 / 46.9,31.8 / 52.2

Story-Adapter,SDXL,35.3 / 57.4,29.6 / 63.0

DiffSensei,SDXL,47.5 / 62.5,31.5 / 65.2

MovieAgent,ROICtrl,32.4 / 51.5,19.9 / 49.8

Eligen,FLUX,35.9 / 56.0,29.7 / 61.7

UNO,FLUX,46.2 / 61.1,39.3 / 59.3

DreamO,FLUX,51.6 / 63.1,38.3 / 58.8

Vlogger,Vlogger,33.9 / 54.2,28.3 / 47.2

RealGeneral,CogVideoX,37.5 / 54.2,38.6 / 52.7

DRA-Ctrl,HunyuanVid,36.2 / 50.2,39.0 / 58.0

DreamingComics (Ours),FramePack,66.6 / 68.1,53.6 / 58.0

_Spatial Control & Generation Metrics_

Method,OCCM Score  $\\uparrow$,Layout Precision  $\\uparrow$,Inception Score  $\\uparrow$,Aesthetic Score  $\\uparrow$

DiffSensei,85.9,42.0,5.53,4.47

MovieAgent,78.8,23.8,8.40,4.63

Eligen,78.5,39.7,8.49,5.81

DreamO,85.7,—,7.86,5.51

DreamingComics (Ours),86.7,61.6,6.81,4.54

_Note: While photorealistic models score higher on standard aesthetic predictors, DreamingComics prioritizes non-photorealistic artistic style fidelity over default photorealistic biases._

_Single-Subject Benchmarking on DreamBench++_

Method,DINO  $\\uparrow$,CLIP-I  $\\uparrow$,CLIP-T  $\\uparrow$

DreamBooth,53.34,75.30,32.26

UNO,56.24,77.96,33.23

DreamO,58.59,79.35,32.96

DreamingComics (Ours),60.50,79.50,32.59

_Layout Generator vs. GPT-4 Performance_

Evaluation Category,Fine-Tuned LLM (Ours),GPT-4 Baseline,Metric Definition

Panel Count Accuracy,100.0%,87.67%,Correct number of panels per page

Page Coverage Ratio,79.14%,29.25%,Collective area covered without empty space

Panel Ordering,99.00%,66.67%,"Adherence to top-to-bottom, right-to-left order"

Valid Character Box,100.0%,57.67%,Reasonable bounding area within panels

Character Count,86.30%,76.47%,Correct number of character boxes per panel

5. Ablation Studies & User Preferences

Ablation of Key Technical Components

Ablation experiments confirm that RegionalRoPE provides the primary spatial decorrelation mechanism, while the Masked Condition Loss prevents boundary attention leakage.

RegionalRoPE,Masked Loss,CIDS (Cross / Self)  $\\uparrow$,CSD (Cross / Self)  $\\uparrow$

$\\boldsymbol{\\times}$,$\\checkmark$,38.7 / 50.3,41.0 / 52.9

$\\checkmark$,$\\boldsymbol{\\times}$,56.6 / 61.2,50.5 / 56.3

$\\checkmark$,$\\checkmark$,58.5 / 63.0,52.9 / 62.4

_Target Timestep ( $t'$ ) Impact Analysis_

Testing across frame sampling timesteps revealed that  $t'=3$  delivers the optimal balance between subject identity preservation and pose/style variation.

Sampling Timestep,CIDS (Cross / Self)  $\\uparrow$,CSD (Cross / Self)  $\\uparrow$,Visual Characteristics

$t = 1$,55.3 / 58.8,50.3 / 56.1,"Rigid copying, poor prompt adjustment"

$t = 5$,55.7 / 58.9,50.2 / 54.3,Minor identity drift

$t = 9$,54.7 / 58.2,49.7 / 56.1,Severe identity and style drift

Ours (  $t = 3$  ),58.5 / 63.0,52.9 / 62.4,Optimal identity preservation & flexibility

Human Evaluation (User Study)

A blind user study involving 26 participants evaluated 20 comparative image sets across four core metrics against baseline models (DreamO, UNO, and GPT-4).

Evaluation Metric,Preference Rate for DreamingComics vs. Baselines

Character Identity Preservation,80.0%

Character Style Fidelity,83.8%

Story Consistency,86.2%

Layout Plausibility,69.2%

6. Key Insights & Notable Quotes

Industrial Production Insights

Commercial implementation demonstrates that migrating from complex multi-component stacks to unified multimodal models significantly accelerates development velocity and reduces latency barriers for mobile applications.

_"By leveraging the advanced editing and instruction capabilities of Gemini 2.5 Flash Image, we were able to support all our use cases. It's now an essential part of our image generation pipelines."_

—  **Samir Nasser Eddine** , Co-Founder of toongether

Academic & Research Insights

The DreamingComics framework proves that video diffusion transformers contain spatial and temporal priors that can be repurposed for single-frame multi-subject story visualization without requiring multi-stage image merging or per-subject fine-tuning.

_"Current story visualization methods tend to position subjects solely by text and face challenges in maintaining artistic consistency... We present a comprehensive evaluation of our approach, showing a 29.2% increase in character consistency and 36.2% increase in style similarity compared to previous methods, while displaying high spatial accuracy."_

—  **Patrick Kwon & Chen Chen** , Institute of Artificial Intelligence, University of Central Florida

_"Unlike previous works that modify RoPE for spatial decorrelation, we use RegionalRoPE for explicit spatial grounding... Our method leverages video model priors while generating a single frame, maintaining a relatively low computation bottleneck. As a result, we can infer a 1280 × 720 image within 17 seconds, over 3× faster than DRA-Ctrl."_

—  **DreamingComics CVPR 2026 Proceedings**