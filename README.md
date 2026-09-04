Heart Disease Prediction Using Decision Tree and Random Forest
Project Objective
The main purpose of this project is to understand tree-based machine learning models and use them for heart disease classification.
The project mainly focuses on two algorithms:
Decision Tree Classifier
Random Forest Classifier
The project also teaches how to identify overfitting, control the complexity of a model, understand feature importance, and evaluate a model using cross-validation.
Step-by-Step Theoretical Explanation
Step: Understand the Dataset
First, we understand the Heart Disease dataset.
The dataset contains information about patients and different health-related characteristics.
Examples of information include:
Age
Gender
Chest pain
Blood pressure
Cholesterol
Blood sugar
Heart rate
Exercise-related symptoms
ECG-related information
Other medical measurements
The dataset also contains a target variable that tells us whether the patient has heart disease.
The purpose of the machine learning model is to learn the relationship between the patient information and the heart disease outcome.
Step: Understand the Problem
This is a classification problem.
Classification means that the machine learning model has to place an observation into a particular category.
In this project, the main categories are:
Patient does not have heart disease
Patient has heart disease
The model learns patterns from existing patient data and uses those patterns to predict the category of a new patient.
Step: Data Preprocessing
Before training a machine learning model, the dataset needs to be prepared.
Real-world datasets may contain:
Missing values
Categorical values
Numerical values
Unnecessary columns
These problems can affect the machine learning model.
Therefore, preprocessing is performed before model training.
Step: Handle Missing Values
Some patient records may not contain information for every feature.
For example, a patient's cholesterol information or another medical measurement may be missing.
Instead of simply removing all records containing missing information, we can replace missing values using appropriate statistical methods.
For numerical features, the median can be used.
For categorical features, the most frequent category can be used.
This allows us to retain useful patient records.
Step: Convert Categorical Data
Machine learning algorithms work with numerical representations.
Some features may contain categories rather than numerical values.
For example, a feature could contain categories such as:
Male
Female
or different types of chest pain.
These categorical values need to be converted into numerical representations.
One-Hot Encoding is useful for this purpose.
It creates separate indicator features for different categories.
Step: Divide the Dataset
The dataset is divided into two important parts:
Training data
Training data is used to teach the machine learning model.
The model looks at the patient characteristics and corresponding outcomes and learns patterns.
Testing data
Testing data is used after training.
It contains data that the model has not used for learning.
This allows us to determine whether the model can generalize to new observations.
Step: Decision Tree Classifier
A Decision Tree is a supervised machine learning algorithm used for classification and regression.
In this project, we use it for classification.
A Decision Tree works similarly to a flowchart.
It repeatedly asks questions about the features and follows different branches depending on the answers.
For example, conceptually:
Is the patient's age above a certain level?
If yes, the tree follows one branch.
If no, it follows another branch.
Then the tree may ask another question about another health feature.
Eventually, the observation reaches a leaf node, where the final prediction is made.
x₁
x₁
x₂
x₂
Give feedback
Step: Understand Tree Structure
A Decision Tree contains several important parts.
Root Node
The root is the first decision made by the tree.
It represents the feature and condition that provides the most useful initial separation of the data.
Internal Node
These are additional decision points.
Each internal node asks another question about a feature.
Branches
Branches represent the possible outcomes of a decision.
Leaf Nodes
A leaf is the final decision or prediction made by the tree.
So the basic structure is:
Root → Decision → Branch → Decision → Branch → Leaf
Step: Train the Decision Tree
During training, the Decision Tree searches for useful conditions that separate the different classes.
It chooses splits based on measures of impurity such as:
Gini impurity
Entropy
The goal is to create groups where observations belonging to the same class are as similar as possible.
The tree continues creating branches until its stopping conditions are reached.
Step: Visualize the Decision Tree
Visualization is an important part of this project.
The tree can be displayed graphically so that we can see:
Which feature is used first
Which features are used later
How the dataset is divided
Which conditions lead to each prediction
How complex the tree has become
Graphviz can be used to create a clear graphical representation of the tree.
This makes the Decision Tree easier to understand and explain.
Step: Understand Overfitting
One of the biggest problems with Decision Trees is overfitting.
Overfitting happens when the model becomes too closely adapted to the training data.
Instead of learning general patterns, the tree may start learning very specific details and noise in the training dataset.
As a result:
Training performance becomes very good, but performance on unseen data becomes worse.
A very deep tree is more likely to overfit.
Step: Control Overfitting
To prevent overfitting, we control the complexity of the Decision Tree.
One important method is controlling the maximum tree depth.
Tree depth determines how many levels of decisions the tree can create.
A shallow tree is simpler.
A very deep tree is more complex.
The goal is to find a suitable tree complexity that learns meaningful patterns without memorizing the training data.
Other techniques can also be used, such as:
Minimum samples required for a split
Minimum samples required in a leaf
Maximum number of leaf nodes
Pruning
Step: Random Forest
After understanding the Decision Tree, we train a Random Forest.
Random Forest is an ensemble learning algorithm.
Instead of relying on one Decision Tree, Random Forest creates many Decision Trees.
Each tree learns from a slightly different sample of the training data and considers different features.
The individual trees make predictions, and Random Forest combines their results to produce the final prediction.
Conceptually:
Training Data → Multiple Decision Trees → Individual Predictions → Combined Prediction
Step: Why Random Forest Is Useful
A single Decision Tree can be sensitive to the training data.
A small change in the data can sometimes produce a significantly different tree.
Random Forest reduces this problem by combining multiple trees.
This generally makes the model:
More stable
More robust
Less dependent on one tree
Better at generalizing to unseen data
Therefore, Random Forest often performs better than a single Decision Tree.
Step: Compare Decision Tree and Random Forest
The next part of the project is to compare the two models.
We evaluate both models using the same testing process
The comparison helps us understand which model performs better on the heart disease prediction task
The Decision Tree has the advantage of being easier to understand and visualize
Random Forest is more complex, but it can provide stronger and more stable preictions.
The comparison should not be based only on one performance measure. We should consider the overall evaluation results.
Step: Feature Importance
Tree-based models can help us understand which features are useful for prediction.
Feature importance describes how much a feature contributes to the model's decision-making process.
For example, the model might determine that certain health-related features are more useful for distinguishing between patients with and without heart disease.
Feature importance can therefore help us answer:
Which patient characteristics are most useful to the model for making predictions?
However, feature importance does not mean that a feature causes heart disease.
It only tells us that the feature was useful for the model's predictions.
Step: Cross-Validation
A single train-test split may not provide a complete picture of model performance.
Therefore, we use cross-validation.
In cross-validation, the dataset is divided into several portions.
The model is trained using some portions and evaluated using another portion.
This process is repeated so that different portions of the dataset are used for validation.
Finally, the performance from the different validation rounds is considered together.
Step: Why Use Cross-Validation
Cross-validation helps us detrmine whether the model performs consistently.
It provides a better understanding of:
Model stability
Generalization ability
Performance variation
Whether the model is dependent on a particular train-test split
For classification problems, Stratified Cross-Validation is particularly useful because it attempts to preserve the class distribution in each fold.
Step: Final Evaluation
After training and evaluating both models, we compare their performance.
The important questions are:
Which model performs better?
Which model generalizes better?
Is the Decision Tree overfitting?
Does controlling tree depth improve generalization?
Does Random Forest provide more stable performance?
Which features are most important?
Does cross-validation support the testing results?
These questions form the main analysis of the project.
Final Understanding of the Project
The complete project can be understood as:
Heart Disease Dataset 
The over all workflow 
Understand the patient features
↓
Clean and preprocess the data
↓
Separate input features and target
↓
Divide data for training and testing
↓
Train Decision Tree
↓
Visualize Decision Tree
↓
Check for overfitting
↓
Control tree complexity
↓
Train Random Forest
↓
Compare the models
↓
Analyze feature iportance
↓
Perform cross-validation
↓
Select and explain the better-performing approach
