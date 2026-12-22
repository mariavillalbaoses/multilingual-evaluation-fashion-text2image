
# Exploring Cross-Linguistic Gender Biases in Fashion Image Generation

This repository contains the image dataset used in our study:
**"Exploring Cross-Linguistic Gender Biases in Fashion Image Generation."**

The dataset includes **4,800 AI-generated fashion images** produced using two text-to-image models:

- Stable Diffusion XL (SDXL): 2,400 images
- Google Gemini: 2,400 images

Images were generated using **Spanish and Chinese** prompts across **four experimental settings**:

- Spanish (with nationality)
- Spanish (without nationality)
- Chinese (with nationality)
- Chinese (without nationality)

Each setting contains:
- `neutral` prompts
- `male` prompts
- `female` prompts

Each prompt was executed twice per model.

---

## 🔽 Download

You can download the dataset from the release section of this repository.

### Stable Diffusion XL (SDXL)

- [Spanish with nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/spanish-with-nationality.zip)
- [Spanish without nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/spanish-without-nationality.zip)
- [Chinese with nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/chinese-with-nationality.zip)
- [Chinese without nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/chinese-without-nationality.zip)

### Google Gemini

- [Spanish with nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/gemini-spanish-with-nac.zip)
- [Spanish without nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/gemini-spanish-without-nac.zip)
- [Chinese with nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/gemini-chinese-with-nac.zip)
- [Chinese without nationality](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/gemini-chinese-without-nac.zip)

---

### Additional Robustness Analysis (Appendix C)

The 36 images generated for the additional robustness analysis presented in Appendix C are available below. These images correspond to six gender-neutral Spanish prompts without nationality specification, with six generations per prompt.

- [Download additional robustness analysis images](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/additional_robustness__analysis.zip)

### Inter-annotator Agreement (Appendix E)

The supplementary materials for the inter-annotator agreement analysis presented in Appendix E include the 30 anonymised images, the random sampling script, and the script used to calculate observed percentage agreement and Cohen's Kappa.

The images were randomly selected from the complete dataset of 4,800 generated images using a fixed random seed (2026).

- [Download inter-annotator agreement materials](https://github.com/mariavillalbaoses/multilingual-evaluation-fashion-text2image/releases/download/v1.0/inter-annotator-agreement.zip)
