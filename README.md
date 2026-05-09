# BART Summarization Pipeline

This project tests whether continued self-supervised adaptation improves summarization performance for a pretrained BART model on XSum news data.

The notebook compares two starting points for abstractive summarization. One model begins from the original pretrained BART checkpoint. The other begins from a checkpoint that is first adapted through masked denoising on article text. After that, both models are fine-tuned under the same supervised setup so the comparison stays fair.

The main outputs are ROUGE scores, generated summary comparisons, and the full training workflow from preprocessing through inference. I included this project because it shows practical transformer training, controlled evaluation, and NLP-focused model comparison rather than just a single fine-tuning run.

## Files

- `bart_summarization_pipeline.ipynb` contains the main notebook
- `notebook_notes.md` contains supporting notes
- `preview.jpg` is the visual used for the portfolio site

## Tools

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- evaluate
- matplotlib

## Running the Project

1. Create an environment and install the packages in `requirements.txt`.
2. Open `bart_summarization_pipeline.ipynb` in Jupyter or Colab with GPU access.
3. Run the notebook from top to bottom.
4. Allow the environment to download the XSum dataset and pretrained model files if needed.

## What This Project Shows

- a controlled comparison between baseline fine-tuning and additional adaptation
- practical sequence-to-sequence training for summarization
- evaluation using both metrics and generated examples
