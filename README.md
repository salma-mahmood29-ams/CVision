CVision: CV-to-Job Matching System

An NLP system that matches a CV against job postings and ranks the best fits. It parses the CV, scores it against 30 postings across 10 career fields using TF-IDF and cosine similarity combined with skill-coverage matching, and predicts the CV's field with a Naive Bayes classifier. The app shows each match with a percentage, the skills the candidate already has, and the skills missing for that role.

Runs fully offline: a single HTML file, no server and no installation.

Stack: Python, scikit-learn, TF-IDF, cosine similarity, Naive Bayes, Gradio.

Completed under the supervision of Dr. [Mohamed Abd Elfattah].
