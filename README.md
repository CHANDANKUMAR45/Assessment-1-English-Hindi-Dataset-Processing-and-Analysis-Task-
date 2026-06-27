English-Hindi NLP Assignments

This repository contains the work completed for two NLP assignments focused on English-Hindi parallel dataset processing and machine translation using a Large Language Model.

---

 Repository Structure

```
├── Assignment1_Dataset_Processing.ipynb
├── Assignment2_Translation_LLM.ipynb
├── english_hindi_dataset.xlsx
├── assessment2_translation_results.xlsx
├── translation_scores.txt
└── README.md
```

---

 Assignment 1: English-Hindi Dataset Processing and Analysis

Objective

Process and clean a large English-Hindi parallel dataset obtained from Hugging Face, apply word count filters, and export the final cleaned dataset to Excel.

 Dataset Source

Hugging Face: [ainlpml/english-hindi](https://huggingface.co/datasets/ainlpml/english-hindi)

The dataset was cloned using Git from the Hugging Face repository. It contains parallel English and Hindi sentences, with one sentence per line in each file (`eng.txt` and `hin.txt`).

Steps Performed

1. Cloned the dataset repository from Hugging Face using the terminal
2. Loaded the English and Hindi sentence files (10,000 lines each)
3. Computed word count for every sentence in both languages
4. Applied word count filter: kept only sentences with 5 to 50 words in both English and Hindi
5. Computed the word count difference between each English-Hindi pair
6. Applied difference filter: retained only pairs where the difference is between -10 and +10
7. Exported the final cleaned dataset to Excel

Output File: `english_hindi_dataset.xlsx`

| Column | Description |
|--------|-------------|
| English Sentences | Original English sentence |
| Hindi Sentences | Corresponding Hindi sentence |
| Word Count (English) | Number of words in the English sentence |
| Word Count (Hindi) | Number of words in the Hindi sentence |
| Difference (Eng - Hin) | Word count of English minus word count of Hindi |

 Result

- Input rows: 10,000
- Rows after filtering: 8,214

### How to Run

1. Open `Assignment1_Dataset_Processing.ipynb` in Google Colab
2. Upload `eng.txt` and `hin.txt` when prompted in Cell 1
3. Run all cells in order
4. The output file `english_hindi_dataset.xlsx` will download automatically

---

 Assignment 2: Translation with LLM

 Objective

Take 100 English sentences from the cleaned dataset, translate them into Hindi using Gemini 1.5 Flash (a Large Language Model), evaluate the translation quality using standard metrics, and save the results.

### Model Used

- **Model**: Gemini 1.5 Flash
- **Provider**: Google AI Studio (free tier)
- **API**: Google Generative AI Python SDK

### Steps Performed

1. Loaded the cleaned dataset from Assignment 1
2. Selected the first 100 English sentences along with their reference Hindi translations
3. Sent each English sentence to Gemini 1.5 Flash with a translation prompt
4. Collected the model-generated Hindi translations
5. Evaluated translation quality using three standard metrics:
   - **BLEU** (Bilingual Evaluation Understudy): measures n-gram overlap between generated and reference translations
   - **CHRF** (Character n-gram F-score): measures character-level overlap, better suited for morphologically rich languages like Hindi
   - **TER** (Translation Edit Rate): measures the number of edits needed to convert the generated translation into the reference
6. Saved the metric scores and sentence-level results to a `.txt` file
7. Exported the translations and scores to Excel

 Output Files

**`assessment2_translation_results.xlsx`**

Sheet 1 - Translations:

| Column | Description |
|--------|-------------|
| # | Sentence number |
| English Sentence | Original English input |
| Reference Hindi | Human reference Hindi translation |
| LLM Translated Hindi | Model-generated Hindi translation |

Sheet 2 - Scores Summary:

| Column | Description |
|--------|-------------|
| Metric | BLEU / CHRF / TER |
| Score | Numeric score |
| Range | 0-100 |
| Better When | Higher or Lower |

**`translation_scores.txt`**

Contains the overall BLEU, CHRF, and TER scores along with sentence-level English, reference Hindi, and translated Hindi for all 100 sentences.

### How to Run

1. Open `Assignment2_Translation_LLM.ipynb` in Google Colab
2. Upload `english_hindi_dataset.xlsx` (output from Assignment 1) when prompted in Cell 1
3. In Cell 4, replace `YOUR_GEMINI_API_KEY_HERE` with your actual Gemini API key
   - Get a free API key at: https://aistudio.google.com
4. Run all cells in order
5. Both output files will download automatically

---

## Requirements

All dependencies are installed automatically inside the notebooks using `pip`. No local installation is required.

| Library | Purpose |
|---------|---------|
| openpyxl | Reading and writing Excel files |
| sacrebleu | Computing BLEU, CHRF, and TER scores |
| google-generativeai | Accessing the Gemini API for translation |

---

How to Reproduce the Full Pipeline

1. Run `Assignment1_Dataset_Processing.ipynb` with the raw dataset files to produce `english_hindi_dataset.xlsx`
2. Run `Assignment2_Translation_LLM.ipynb` with that Excel file and a valid Gemini API key to produce `assessment2_translation_results.xlsx` and `translation_scores.txt`

---

Notes

- The Gemini API free tier is sufficient to run all 100 translations
- A delay of 0.5 seconds is added between API calls to avoid rate limiting
- CHRF is recommended as the primary metric for Hindi translation evaluation due to its character-level matching, which handles Hindi script better than word-level metrics like BLEU
