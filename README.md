Built an MLP with 42 inputs, 32- and 16-unit ReLU hidden layers, 20% dropout and sigmoid output for bank
marketing response prediction on 750,000 records. Applied one-hot encoding, stratified splitting and training-set
standardization; trained with Adam and binary cross-entropy for 20 epochs. Achieved 92.92% accuracy, 73.11%
precision, 65.36% recall, F1 of 0.6901 and ROC-AUC of 0.9608 on 150,000 holdout records.

Applied K-Means to 750,000 records with 42 standardized features; evaluated five cluster configurations using inertia and identified
three segments of approximately 210K, 217K and 324K records. Benchmarked classifiers for reproducing cluster-generated labels.

Benchmarked Logistic Regression, Random Forest and MLP on 750,000 records with 42 encoded features. A 100-tree Random Forest
achieved 93.19% accuracy, 75.67% precision and 0.698 F1 on 150,000 holdout records; improved recall from 50.99% to 64.74% over
Logistic Regression.

Engineered 66 features from 1,250 filtered records; combined Linear Regression and a 200-tree Random Forest to achieve holdout
R2 = 0.9116 and RMSE of $22,237, an 8.92% reduction versus Linear Regression. Generated predictions for 1,459 test properties.

Built a TensorFlow/Keras MLP with 66 inputs and hidden layers of 64, 32 and 16 units; trained with Adam and MSE for 100 epochs,
achieving final validation RMSE of approximately $34,341.

• Built a convolutional neural network in TensorFlow/Keras to classify images across the 10 CIFAR-10 categories.
• Designed a three-block convolutional architecture with 32, 64, and 128 filters, max-pooling, a 128-unit dense layer,
and dropout regularization.
• Trained the model for 10 epochs with batch size 64 and a 20% validation split; tracked training/validation accuracy
and loss.
• Evaluated test performance and inspected predictions using a confusion matrix and class-level visualizations.
