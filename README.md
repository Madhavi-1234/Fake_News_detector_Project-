**Fake News Detection System**

A machine-learning and deep-learning project that analyses a news article and predicts whether its writing resembles REAL or FAKE news based on patterns learned from the WELFake dataset.
Important: This is a text-classification research demo, not a fact-checking tool. A prediction or confidence score does not establish whether a news story is true.

Project Overview
Fake news can spread quickly, while manually checking every article is difficult. This project builds a system that accepts either pasted news text or an article URL and analyses it using multiple machine-learning and deep-learning models.

The project compares seven approaches under a train/validation/test evaluation setup, investigates how the models behave on a recent article, and examines whether they may rely on dataset-specific shortcuts such as publisher names or webpage boilerplate.
Key Highlights
- Trained and compared 7 models across classical ML, deep learning, and transformer-based approaches.
- Used the WELFake dataset; 63,275 articles remained after cleaning.
- Corrected the reversed label direction after checking Reuters-dateline articles.
- Used a stratified 70% / 15% / 15% train/validation/test split.
- Selected the best model using validation F1; evaluated the test set once.
- Built a demo that accepts pasted text or a news-article URL.
- Tested the models on a recent article and analysed possible shortcut-learning behaviour.
Models Compared
1. Logistic Regression
2. Naive Bayes
3. Linear SVM
4. Random Forest
5. XGBoost
6. BiLSTM
7. DistilBERT
Dataset
Dataset: WELFake
- Original dataset size: 72,134 articles.
- After removing duplicates: 63,678 articles.
- Final cleaned dataset used: 63,275 articles.
- Approximate class distribution: 55% REAL and 45% FAKE.
Label verification
The downloaded labels were checked using articles beginning with a Reuters dateline. Of 21,058 such articles, 21,050 carried label 0. Based on this check, the label direction was corrected to:
Label	Meaning
0	FAKE
1	REAL


Data split
Split	Articles
Training	44,291
Validation	9,492
Testing	9,492
Total	63,275


Duplicate removal and stratified splitting were used to reduce the risk of data leakage. TF-IDF was fitted on the training data only.
Methodology
1. Data preparation: Load WELFake, remove duplicate articles, clean the text, and verify label direction.
2. Preprocessing: Apply text cleaning and lemmatization for TF-IDF and BiLSTM. Use lighter cleaning for DistilBERT.
3. Feature extraction: Use TF-IDF with 8,000 features and unigram/bigram features for the classical models.
4. Model training: Train and compare the seven models.
5. Model selection: Select the best model using validation F1-score.
6. Final evaluation: Evaluate the selected models on the held-out test set.
7. Demo: Accept pasted text or a URL, extract article text, and show predictions from the models.
Technologies Used
- Python
- Pandas
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Hugging Face Transformers
- PyTorch
- NLTK
- Trafilatura
- ipywidgets
- Google Colab
- Git and GitHub
Results
The following results are from the final notebook run. Models are ordered by validation F1-score.
Model	Validation F1	Test Accuracy	Test F1	Test ROC-AUC
DistilBERT	0.9927	0.9917	0.9924	0.9996
XGBoost	0.9617	0.9593	0.9628	0.9925
BiLSTM	0.9577	0.9550	0.9585	0.9910
Linear SVM	0.9547	0.9522	0.9563	0.9898
Logistic Regression	0.9546	0.9521	0.9562	0.9897
Random Forest	0.9414	0.9387	0.9452	0.9869
Naive Bayes	0.8641	0.8604	0.8691	0.9366


Best-performing model: DistilBERT, with a test F1-score of approximately 0.992.
Generalisation Check and Important Findings
A recent article dated 28 November 2026 was also tested. Five of the seven models predicted FAKE, while Naive Bayes and Random Forest predicted REAL. DistilBERT predicted FAKE with a reported 99.99% confidence.

This single-article test is not enough to measure generalisation statistically, but it exposed an important limitation. Analysis of influential words indicated that some models may rely on publisher names and webpage-layout text, such as image credits and page boilerplate, rather than learning reliable signals of truth.

Therefore:
- High test scores on WELFake do not guarantee reliable predictions on recent news.
- A model's confidence is not proof that its prediction is correct.
- The system identifies patterns similar to its training data; it does not independently verify claims or sources.
Demo
The notebook includes a demo that can analyse:
- News text pasted by the user.
- A news article supplied through a URL.
The link-reading pipeline uses Trafilatura. Invalid links, blocked addresses, and very short inputs are handled with an explanatory message rather than forcing a prediction.
Google Colab notebook
The notebook link is intentionally left as an editable placeholder. Add the shareable Colab URL when you are ready:

Open the project notebook in Google Colab
https://colab.research.google.com/drive/1thhLl4tdPPUb6Uppr0rBaQ3QR54YESaf?usp=sharing

- The main training dataset is largely based on older news articles and may not represent current news.
- Dataset labels and publisher patterns can introduce shortcuts that models learn.
- The recent-article check currently covers one article and should not be treated as a statistically reliable benchmark.
- DistilBERT was fine-tuned on a 20,000-article training sample for two epochs due to GPU-time limitations.
- The output is a text-pattern prediction, not a factual verification or a substitute for trusted journalism and independent source-checking.
Future Improvements
- Add the NELA-GT-2022 dataset and compare performance on recent news.
- Test on websites that were not present in training data.
- Collect 30–50 recent articles with independently verified labels.
- Block or analyse publisher and webpage-layout terms, then compare results before and after.
- Repeat experiments with multiple random seeds.
- Tune and calibrate prediction confidence.
- Complete the final report, documentation, and web demo.
Project Status
Reported progress: 65%

The seven-model comparison, corrected data pipeline, and notebook demo have been completed. Cross-dataset evaluation, recent-data testing, and further generalisation checks are planned next.
Research Reference
The project is based on the WELFake dataset and draws on research into fake-news detection, misinformation datasets, and cross-dataset generalisation.

Key references:
1. P. K. Verma et al., “WELFake: Word Embedding Over Linguistic Features for Fake News Detection,” IEEE Transactions on Computational Social Systems, 2021.
2. W. Y. Wang, “‘Liar, Liar Pants on Fire’: A New Benchmark Dataset for Fake News Detection,” ACL, 2017.
3. M. Gruppi, B. D. Horne, and S. Adali, “NELA-GT-2022: A Large Multi-Labelled News Dataset for the Study of Misinformation in News Articles,” 2022.
4. S. Vosoughi, D. Roy, and S. Aral, “The spread of true and false news online,” Science, 2018.
5. N. Capuano et al., “Content-based fake news detection with machine and deep learning: a systematic review,” Neurocomputing, 2023.
6. J. Alghamdi, S. Luo, and Y. Lin, “A comprehensive survey on machine learning approaches for fake news detection,” Multimedia Tools and Applications, 2024.
7. P. Dell'Oglio et al., “An Experimental Comparison of the Most Popular Approaches to Fake News Detection,” Information Sciences, 2026.
8. H. Calvo and M. H. Laureano, “High Accuracy, Low Generalization: Structural Homogeneity and Cross-Dataset Evaluation in Fake-News Benchmarks,” InDor @ LREC, 2026.
This repository documents an academic project. Results are specific to the reported dataset, split, and experiment; they should not be interpreted as proof of real-world fact-checking accuracy.
