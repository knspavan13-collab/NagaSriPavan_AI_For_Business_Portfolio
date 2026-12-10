# Applied AI Solutions for Business and Technology

**Student Name: Naga Sri Pavan Kambhampati**<br>
**University: Southwest Baptist University**<br>
**Course: Applied AI: Solutions for Business and Technology (CIS-5523-HYB2C)**<br>

---

## Reflection

Throughout this course, I learned how Artificial Intelligence and Machine Learning can be used to solve real business and technology problems. Over seven projects, I worked through the full machine learning workflow, from exploring and preparing data to training, evaluating and tuning models.

I began with an end-to-end regression project on California housing data. There I compared Linear Regression, Decision Tree and Random Forest models, and I improved the results with GridSearchCV and RandomizedSearchCV. I then moved on to Classification, Support Vector Machines, Decision Trees, Dimensionality Reduction, Artificial Neural Networks and Natural Language Processing.

These projects taught me several things that I will keep using:

- Accuracy alone can be misleading. In my MNIST digit-3 classifier, the mean cross-validation accuracy was about 95.8%, but recall was only about 65.5%. Precision, recall, F1-score, the confusion matrix and the ROC-AUC curve gave me a more honest picture.
- Models need scaled data. My LinearSVC failed to converge on the Wine dataset until I standardized the features with a pipeline.
- Tuning matters. In Project 1, the Random Forest RMSE improved from about $46,938 to about $42,107 after RandomizedSearchCV.
- Fitting the training data too well is a problem. The Decision Tree had a training RMSE of 0 but a much higher validation error, which showed me overfitting.
- Reducing dimensions saves time. Applying PCA to MNIST cut the SGDClassifier training time from about 3 minutes 48 seconds to about 41 seconds.
- Text has to become numbers first. Using tokenization, preprocessing and Bag-of-Words, my neural network reached about 98.4% accuracy on the SMS spam test set.

I also became more comfortable with Python, Google Colab and Jupyter Notebook, and with the libraries NumPy, Pandas, Matplotlib, Scikit-learn and TensorFlow/Keras. These assignments improved my problem-solving, my analytical thinking and my ability to explain results in my own words.

Overall, this course gave me a strong foundation in AI and Machine Learning. I can now choose a suitable algorithm, train and evaluate it, and explain what the results mean for a business decision.

## AI Statement

I used Generative AI tools such as Gemini and ChatGPT as a learning assistant during these projects. I used them to understand assignment instructions, clarify concepts such as perceptrons, PCA, kernel SVMs and Bag-of-Words, understand error messages and organize my notebooks. I did not use AI to invent or make up any model results. I ran all of the code myself, checked the outputs, and wrote my explanations and reflections in my own words. I used AI as a supporting tool, and I take responsibility for the work I submitted and for understanding the concepts behind it.

## Projects Completed in This Course

### Project 1 – Chapter 2: End-to-End Machine Learning Project
A written report based on the California housing notebook. I explored the data with maps and scatter plots, compared Linear Regression, Decision Tree and Random Forest models using 10-fold cross-validation, and tuned the model with GridSearchCV and RandomizedSearchCV. My best RMSE was about $42,107.

### Project 2 – Chapter 3: Classification
Built a binary classifier on the MNIST dataset that predicts whether a digit is a 3. I evaluated it with cross-validation accuracy, precision, recall, F1-score, a confusion matrix and the ROC curve with its AUC score.

### Project 3 – Chapter 5: Support Vector Machines
Trained linear and kernel (RBF) SVM classifiers on the Wine dataset. I used feature scaling and RandomizedSearchCV to tune `C` and `gamma`, and I also tried an SVM for regression.

### Project 4 – Chapter 6: Decision Trees
Explored how Decision Trees make predictions by splitting data on conditions, how they overfit, and where they are used in the real world, such as fraud detection and product recommendations.

### Project 5 – Chapter 8: Dimensionality Reduction
Used PCA and t-SNE on the MNIST dataset. I compared a Random Forest and an SGDClassifier before and after reducing the dimensions, and saw a clear drop in training time.

### Project 6 – Chapter 10: Artificial Neural Networks
Built a Keras Sequential neural network (Flatten layer, Dense layers with 300 and 100 neurons using ReLU, and a 10-neuron softmax output) to classify handwritten digits. It reached about 97% accuracy on the test set.

### Project 7 – Chapter 16: Natural Language Processing
Built an end-to-end SMS spam detector. I covered dataset exploration, text preprocessing and tokenization, Bag-of-Words, and a TensorFlow neural network. The test accuracy was about 98.4%.

## Technologies and Tools Used

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Natural Language Processing techniques (tokenization, Bag-of-Words)
- GitHub

## Link to Project Notebooks and Documents

All my completed projects, including the Project 1 report and the six project notebooks, are organized in my Google Drive portfolio folder.

[**View My Applied AI Portfolio – Google Drive**](https://drive.google.com/drive/folders/1WjehyWcePrUW11dKlNzjiATOxQEDMSxt?usp=sharing)

---

## Conclusion

Completing these seven projects was a valuable learning experience. Each assignment let me connect the theory from the textbook to hands-on programming, and my understanding of machine learning improved step by step.

This course has increased my interest in Artificial Intelligence and its use in business and technology. I look forward to applying these skills to future projects and real-world problems.

**Thank you for visiting my Applied AI Learning Portfolio!**
