# Chisom Rutherford

I'm an applied AI engineer. I build LLM systems, the evals that test them and the data underneath them. Most of my work is in medicine, where a wrong answer has a cost.

### RL environments

I design environments for decisions under scarcity. In the clinical one, an agent treats patients whose condition is hidden. Tests cost money, take time and run out of stock. The clock runs and the budget is fixed. Scoring covers survival, speed and cost. The design puts frontier models and doctors under the same limits, and works as both an eval and a training environment.

### Evals

**LLM labelling, validated against clinicians**<br>
A pipeline that segments and classifies more than 30,000 real queries from doctors. Five clinicians labelled the validation set without seeing the model's answers. The pass mark was fixed before anyone started. Analysis uses chance-corrected agreement and cluster bootstrap intervals.

**LLM judge for production answers**<br>
Scores live answers on faithfulness, clinical accuracy, safety, completeness and citation integrity. Answers that users flagged are checked first. Clinician reviews are stored separately, so the judge never overwrites a human.

### LLM systems

**[Housejob.ng](https://housejob.ng)**<br>
Clinical decision support for doctors in Nigeria. More than 1,600 doctors and 40,000 queries. I designed and built the backend.

- Retrieval starts while the query planner is still streaming, which cuts the wait for an answer.
- When a missing fact would make an answer unsafe, the system asks before it answers.
- Each role (planner, writer, judge) can switch between OpenAI, Anthropic and self-hosted models through config.
- Every request is traced from planning to final answer.
- Blinded model comparisons and cost profiling cut inference costs by more than 95%.

### Model training

I train classifiers on foundation model embeddings and convolutional networks on medical images. I'm writing a small language model from scratch, starting at the tokenizer. Post-training is my main focus for 2027.

### Open work

- **[NSTG 2022 Structured Clinical Dataset](https://github.com/chisomrutherford/nigeria-clinical-guidelines-dataset)** turns Nigeria's treatment guidelines into clean JSON for 270 conditions. Also on [Hugging Face](https://huggingface.co/datasets/chisomrutherford/nigeria-clinical-guidelines-dataset).
- **[Breath sound classification](https://github.com/chisomrutherford/hear-breath-sound-classification)** trains classifiers on embeddings from Google's HeAR audio model.

### Tools

`Python` `FastAPI` `Pydantic` `Pinecone` `Langfuse` `OpenAI` `Anthropic` `scikit-learn` `TensorFlow` `Next.js` `Docker`

### Background

I'm also a medical doctor. I published a first-author paper on AI-assisted chest X-ray screening for tuberculosis in the *Cross River Journal of Medicine* (2026).

[LinkedIn](https://www.linkedin.com/in/chisomrutherford) · [X](https://x.com/rutherfordml) · [Medium](https://rutherfordco.medium.com) · [Email](mailto:chisomrutherford@gmail.com)
