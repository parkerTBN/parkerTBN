# Tran Bao Nguyen

I'm an AI student at FPT University in Ho Chi Minh City, Vietnam, seeking an AI engineering internship. I study how models behave in difficult cases, from harmless motion that triggers a video alarm to severe collisions that a classifier misses.

## Selected research and projects

### Reducing false alarms in surveillance video · ISDS 2026

I co-authored a paper on using crowd, lighting, and motion cues to refine a video detector's predictions. In a target-domain experiment, our **962-parameter** module reduced the false positive rate **from 38.6% to 22.2% at matched recall**. [Conference paper on Springer](https://doi.org/10.1007/978-981-92-7408-6_12)

### Predicting traffic collision severity · Accepted manuscript

I co-authored a study of **208,968 collision records** with a 90:1 class imbalance. Adjusting the decision threshold of a cost-sensitive random forest increased recall for severe or fatal collisions **from 6.3% to 84%**. I also built a command-line prototype for flagging high-risk incidents.

### Vietnamese legal question answering · UIT Data Science Challenge 2026

My team, **FPT-0warning**, placed **4th in the private phase of Subtask 2** (METEOR 0.6307, ROUGE-L 0.6097). We combined BM25 and dense retrieval to find relevant legal passages, reranked them, and used Qwen3.5-2B to generate answers.

**Tools:** Python, PyTorch, OpenCV, scikit-learn, pandas, Git
