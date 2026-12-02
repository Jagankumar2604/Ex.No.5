# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## REGISTER NUMBER: 212225100018

## PROJECT TITLE

**Smart Crop Advisory System for Small and Marginal Farmers**

## AIM

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from an engineering project. The responses are evaluated based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. Claude AI

## EXPERIMENT OVERVIEW

In this experiment, a real-world engineering problem is selected from the Smart Crop Advisory System project. The same problem is given to AI tools using different prompting techniques.

The generated responses are compared to understand how different prompting techniques affect the quality, accuracy, and depth of AI-generated solutions.

# Procedure

## STEP 1 – SELECT THE ENGINEERING PROBLEM

**Project Title:** Smart Crop Advisory System for Small and Marginal Farmers.

**Problem Statement:**

Small and marginal farmers face difficulties in selecting suitable crops due to changes in soil conditions, rainfall, temperature, humidity, and nutrient availability. Traditional crop selection methods may lead to poor productivity and financial losses.

There is a need for an intelligent system that analyzes soil and weather conditions and recommends suitable crops using Artificial Intelligence and Machine Learning.

**Selected Engineering Scenario:**

Develop an AI-based Smart Crop Advisory System that analyzes soil nutrients such as Nitrogen, Phosphorus, Potassium, soil pH, temperature, humidity, and rainfall to recommend the most suitable crops to farmers.

## STEP 2 – WRITE THE BASE PROMPT

**Definition:**

A Base Prompt is a simple instruction that describes the problem without using advanced prompting techniques or detailed instructions.

**Base Prompt:**

"Develop a Smart Crop Advisory System that helps farmers select suitable crops based on soil nutrients and weather conditions."

**Generated Output:**

A Smart Crop Advisory System can be developed using Machine Learning algorithms. It collects soil and weather information and analyzes the data to recommend suitable crops.

The system considers nitrogen, phosphorus, potassium, soil pH, temperature, humidity, and rainfall. A machine learning model predicts suitable crops based on these parameters and displays recommendations to farmers.

## STEP 3 – APPLY DIFFERENT PROMPTING TECHNIQUES

### Technique 1 – Straightforward Prompting

**Definition:**

Straightforward Prompting provides a direct and simple instruction to an AI model to generate a specific solution.

**Prompt:**

"Suggest an AI-based method to recommend suitable crops using soil nutrients, temperature, humidity, rainfall, and soil pH. Explain the working process and suitable machine learning algorithms."

**Generated Output:**

An AI-based crop recommendation system can use the Random Forest classification algorithm to predict suitable crops.

Working process:

1. Collect soil and weather data.
2. Preprocess the collected dataset.
3. Extract important features.
4. Train a Random Forest model.
5. Predict suitable crops.
6. Display crop recommendations to farmers.

### Technique 2 – Few-shot Prompting

**Definition:**

Few-shot Prompting provides a few examples to the AI model so that it understands the expected input and output format.

**Prompt:**

"Develop a crop recommendation system using the following examples.

Example 1:
Input: High nitrogen, moderate phosphorus, high rainfall.
Output: Recommend a suitable crop based on the complete soil and weather conditions.

Example 2:
Input: Low nitrogen, moderate potassium, low rainfall.
Output: Recommend a suitable crop based on the complete soil and weather conditions.

Now design a machine learning-based crop recommendation system that accepts nitrogen, phosphorus, potassium, temperature, humidity, rainfall, and pH as input. Explain the algorithm and prediction process."

**Generated Output:**

A crop recommendation system can be developed using a Random Forest classifier.

1. Collect agricultural datasets.
2. Use the seven input features.
3. Clean and preprocess the data.
4. Train the Random Forest classification model.
5. Evaluate the model using test data.
6. Predict the suitable crop based on new input values.

The model should use actual agricultural training data to produce reliable recommendations.

### Technique 3 – Persona Pattern

**Definition:**

Persona Pattern assigns a specific professional role to the AI model to generate responses from that expert's perspective.

**Prompt:**

"Act as an experienced Agricultural Data Scientist and Machine Learning Engineer. Design a Smart Crop Advisory System for small and marginal farmers. Explain the dataset requirements, preprocessing methods, machine learning algorithm, model evaluation, and deployment approach. Consider affordability and ease of use for farmers."

**Generated Output:**

As an Agricultural Data Scientist, I recommend developing the system using Python and Machine Learning.

**Recommended technologies:**

1. Python – Programming language.
2. Pandas and NumPy – Data preprocessing.
3. Scikit-learn – Machine learning model development.
4. Random Forest – Crop classification.
5. Flask – Web application development.
6. HTML and CSS – User interface.
7. MySQL – Database management.

The system should provide simple crop recommendations through a user-friendly interface. It should also support regional languages to improve accessibility for farmers.

### Technique 4 – Chain of Thought / Step-by-Step Prompting

**Definition:**

This prompting technique asks the AI model to organize a complex problem into smaller steps and explain the solution in a structured sequence.

**Prompt:**

"Design a Smart Crop Advisory System step by step. Explain the complete development process, starting from agricultural data collection, preprocessing, feature selection, model training, evaluation, and final crop prediction. Include the technologies required at each stage."

**Generated Output:**

**Step 1: Data Collection**

Collect agricultural data containing nitrogen, phosphorus, potassium, temperature, humidity, rainfall, and soil pH.

**Step 2: Data Preprocessing**

Remove missing values, duplicate records, and incorrect data.

**Step 3: Feature Selection**

Identify the important soil and environmental features required for crop prediction.

**Step 4: Model Training**

Train a Random Forest classification model using the prepared agricultural dataset.

**Step 5: Model Evaluation**

Evaluate the model using accuracy, precision, recall, and F1-score.

**Step 6: Crop Prediction**

Provide soil and weather information as input to predict a suitable crop.

**Step 7: System Deployment**

Deploy the trained model through a web application so that farmers can access crop recommendations.

### Technique 5 – Role-Based Problem-Solving Prompting

**Definition:**

Role-Based Problem-Solving Prompting instructs the AI model to solve a problem from a specific technical role while considering practical engineering requirements and limitations.

**Prompt:**

"Act as a Full-Stack AI Developer. Design a complete Smart Crop Advisory System for small and marginal farmers. Provide a system architecture, software requirements, hardware requirements, database design, machine learning workflow, and implementation plan. Consider low internet connectivity, affordability, and mobile accessibility."

**Generated Output:**

A Smart Crop Advisory System can be developed using a web-based architecture.

**Software Requirements:**

1. Python
2. Scikit-learn
3. Flask
4. HTML and CSS
5. MySQL

**Hardware Requirements:**

1. Computer or laptop.
2. Soil moisture sensor.
3. Temperature and humidity sensor.
4. Soil nutrient testing equipment or laboratory data.

**System Architecture:**

1. Input Layer – Collect soil and weather information.
2. Processing Layer – Clean and preprocess the data.
3. Machine Learning Layer – Predict suitable crops.
4. Application Layer – Display crop recommendations.
5. Database Layer – Store farmer and agricultural information.

**Expected Outcome:**

The system provides crop recommendations based on the available agricultural data and helps farmers make informed crop selection decisions.

## STEP 4 – RUN EXPERIMENTS WITH CHATGPT

The same engineering problem is tested using the Base Prompt and the improved prompts.

The generated responses are recorded and compared based on the following factors:

1. Quality of the response.
2. Accuracy of the information.
3. Depth of explanation.
4. Completeness of the solution.
5. Practical feasibility.

## STEP 5 – COMPARISON AND EVALUATION TABLE

### A. Comparison of Base and Improved Prompts

| Evaluation Criteria | Base Prompt | Improved Prompts |
|---|---|---|
| Quality | Basic solution | More structured solution |
| Accuracy | General information | More specific requirements |
| Depth | Limited explanation | Detailed explanations |
| Completeness | Basic workflow | Covers multiple development stages |
| Feasibility | Limited technical details | Includes technologies and implementation |

### B. Comparison of Prompting Techniques

| Prompting Technique | Main Output | Effectiveness |
|---|---|---|
| Straightforward | Direct technical solution | Good |
| Few-shot | Example-based solution | Very Good |
| Persona | Expert-oriented solution | Very Good |
| Chain of Thought | Step-by-step workflow | Excellent |
| Role-Based | Complete engineering design | Excellent |

### C. AI Tool Comparison

The same prompts can also be tested in ChatGPT, Google Gemini, and Claude.

| AI Tool | Quality | Accuracy | Depth |
|---|---|---|---|
| ChatGPT | To be evaluated | To be evaluated | To be evaluated |
| Google Gemini | To be evaluated | To be evaluated | To be evaluated |
| Claude | To be evaluated | To be evaluated | To be evaluated |

## STEP 6 – ANALYSIS AND OBSERVATIONS

**1. How does prompt clarity impact response quality?**

Clear prompts provide better instructions to AI models. They help generate relevant, organized, and detailed responses.

**2. Do improved prompts provide better results than base prompts?**

Yes. Improved prompts generally provide more detailed and structured responses because they include specific requirements, expected outputs, and additional context.

**3. Are there situations where base prompts work equally well?**

Yes. Base prompts are suitable for simple questions, definitions, and general explanations where detailed instructions are not necessary.

**4. Which prompting technique is more effective for engineering problems?**

Step-by-step prompting and Role-Based Problem-Solving Prompting are useful for complex engineering problems because they help organize technical requirements and implementation steps.

## STEP 7 – FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Role-Based Problem-Solving Prompting**

**Reason for Selection:**

Role-Based Problem-Solving Prompting is selected because it generates a practical engineering solution by considering the technical requirements, software, hardware, system architecture, and implementation process.

### Refined / Final Prompt

"Act as an expert AI and Agricultural Data Scientist. Develop a complete Smart Crop Advisory System for small and marginal farmers using Machine Learning.

The system must analyze nitrogen, phosphorus, potassium, soil pH, temperature, humidity, and rainfall to recommend suitable crops.

Include:

1. Project architecture and workflow.
2. Dataset collection and preprocessing.
3. Suitable machine learning algorithms.
4. Model training and evaluation.
5. Python implementation.
6. Database and web application development.
7. User-friendly dashboard.
8. Engineering feasibility and limitations.
9. Expected benefits and future improvements.

Ensure the solution is affordable, scalable, easy to use, and suitable for real-world agricultural applications."

## STEP 8 – ENGINEERING VALIDATION

The proposed system should be validated before real-world implementation.

| Validation Parameter | Validation Method |
|---|---|
| Prediction Accuracy | Test the model using unseen agricultural data |
| Data Quality | Check missing values and incorrect records |
| Model Performance | Evaluate precision, recall, and F1-score |
| System Functionality | Test input and crop recommendation modules |
| Usability | Test the application with sample users |
| Reliability | Test different soil and weather conditions |

**Expected Validation Outcome:**

The system should provide reliable crop recommendations when tested with valid agricultural data. The predictions must be checked against agricultural references and expert knowledge before providing recommendations to farmers.

## CONCLUSION

In this experiment, different prompting techniques were applied to the Smart Crop Advisory System engineering problem. The generated responses were compared based on quality, accuracy, depth, completeness, clarity, and feasibility.

The experiment demonstrates that improving prompt structure and providing sufficient context can improve the usefulness of AI-generated engineering solutions. Role-Based Problem-Solving Prompting was selected as the final technique because it provides a comprehensive engineering development approach.

## RESULT

Thus, different prompting techniques were successfully applied to the selected engineering problem, and their effectiveness was compared and evaluated through response analysis.
