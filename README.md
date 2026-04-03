# Project4



## Task Description

**Main Task**: Given an image and a question, generate an answer and then produce an explanation for that answer.

The notebook loads the raw VQA question, answer, and explanation JSON files, flattens them into pandas dataframes, merges them on `question_id`, and samples a small reproducible subset for experimentation. It then loads the referenced COCO images from `data/images/train2014/`, generates captions with BLIP or BLIP2, uses those captions plus the question to predict answers with FLAN-T5, and finally generates explanations from either the predicted answer or the ground-truth answer. Metric computation is done with METEOR and ROUGE after the generated text is produced.

### Subtasks

#### Task 1: Answer Prediction.  

Inputs: Questions and generated image captions.  

Process: The notebook creates a caption for each image with BLIP/BLIP2, then feeds the question and caption into FLAN-T5 to predict an answer. The generated answer is stored in the `answer_flan` column.  

Prompt: “Given the caption, provide an answer for the question provided below. “  

  

#### Task 2: Generate Explanations.  

Inputs: Questions, captions, and `answer_flan`.  

Process: The notebook reuses the generated answer from Task 1 and asks FLAN-T5 to explain why that answer fits the image-question pair. The output is stored in the `explain_flan` column.  

Prompt: “Based on the following data provided, answer the following question: Why is that the answer? Give an explanation/rationale for the answer provided.”  


#### Task 3: Generate Explanations using ground truth answers.  

Inputs: Questions, captions, and the ground-truth answers from the dataset.  

Process: This follows the same explanation-generation step as Task 2, but it conditions FLAN-T5 on the reference answer instead of the predicted answer. The output is stored in the `explain_flan` column for the gold-answer variant and in `explain_flan_gen` for the version generated from Task 1 predictions.  

Prompt: “Based on the following data provided, answer the following question: Why is that the answer? Give an explanation/rationale for the answer provided.”  


## Required JSON Data Files

Place the following files in the `data/` directory before running the notebook:

- `data/v2_OpenEnded_mscoco_train2014_questions.json`
- `data/v2_mscoco_train2014_annotations.json`

Download sources:

- Questions: `https://cvmlp.s3.amazonaws.com/vqa/mscoco/vqa/v2_Questions_Train_mscoco.zip`
- Annotations: `https://cvmlp.s3.amazonaws.com/vqa/mscoco/vqa/v2_Annotations_Train_mscoco.zip`


- Dataset page for files and related resources (including explanation data): `https://visualqa.org/download.html`


## How to run:

**Jupyter Notebook:** The entire script can be executed by running the following notebook: `VQA_X_by_LLMs.ipynb`.

## Outputs

The notebook writes CSV outputs into the project root directory. Intermediate results include the sampled merged dataset and the caption-augmented dataset. Final results include the generated-answer and generated-explanation columns, along with evaluation outputs that are printed in the notebook and summarized in the `meteor` and `rouge` variables.

The save helper in the notebook appends a timestamp when writing files, so repeated runs create separate CSV snapshots instead of overwriting earlier results. Example output files in the repository include `dataset_with_captions_BLIP.csv`, `final_dataset_with_gen.csv`, and timestamped variants created by the save helper.