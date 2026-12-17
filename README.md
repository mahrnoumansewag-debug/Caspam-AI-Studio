# CASPAM AI Studio

An interactive, browser-based Artificial Intelligence learning environment for **CS 205 – Artificial Intelligence (BS AI, Semester III)**. CASPAM AI Studio turns core AI concepts into hands-on experiments, visual demonstrations, and explainable outputs.

> **Project status:** Educational interactive prototype

## Overview

CASPAM AI Studio is designed to help learners explore how intelligent systems represent knowledge, reason over facts, search through problem spaces, make predictions, and evaluate model performance. Each laboratory provides visible inputs and outputs so users can experiment with parameters and understand how a result is produced.

## Features

### 1. AI Foundations
- Introduces perception, reasoning, and action in intelligent agents.
- Explains the agent architecture: Environment → Sensors → Agent → Actuators → Environment.
- Includes a PEAS example for an autonomous route planner.

### 2. Mathematical & Logical Foundations
- Propositional logic simulator for evaluating the implication **P → Q**.
- Euclidean distance calculator for two-dimensional points.

### 3. Knowledge Representation & Reasoning
- Rule-based knowledge base with facts and IF–THEN rules.
- Forward-chaining inference demonstration.
- Semantic network concepts and explainable inference trace.

### 4. Search & Optimization Lab
- Interactive graph traversal using:
  - Breadth-First Search (BFS)
  - Depth-First Search (DFS)
- Select a starting node and inspect the traversal order.

### 5. AI Algorithm Workbench
- k-Nearest Neighbours (k-NN) classification demo.
- Adjust two input features and inspect the nearest training examples and predicted class.

### 6. Interactive AI Playground
- Nim game against a simple strategy-based computer opponent.
- Single-neuron playground with adjustable inputs, weights, bias, and sigmoid activation.
- Animated three-stage AI processing pipeline.

### 7. Experimentation & Performance Evaluation
- Editable confusion-matrix values.
- Calculates accuracy, precision, recall, and F1-score.

### 8. Real-world Applications
- Route planning and navigation.
- Rule-based learning advisor.
- Intelligent game opponents.

### 9. Competition Rubric & Viva Studio
- Maps project features to assessment criteria.
- Includes categorized viva questions.
- Provides a project documentation checklist.

## Technology Stack

- **HTML5** – page structure and content
- **CSS3** – responsive layout, visual styling, animations, and interactive states
- **Vanilla JavaScript** – calculators, simulations, search algorithms, game logic, and evaluation metrics

The current prototype is a static front-end application. It does not require a backend, database, package installation, or API key.

## Getting Started

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/mahrnoumansewag-debug/Caspam-AI-Studio.git
   ```

2. Open the project folder:

   ```bash
   cd Caspam-AI-Studio
   ```

3. Open `index.html` in a modern web browser.

You can also use the **Live Server** extension in Visual Studio Code for local development.

> Make sure the project's `index.html` file is present in the repository root.

## Project Structure

Once the application file is added, the basic structure is:

```text
Caspam-AI-Studio/
├── index.html       # Main application (HTML, CSS, and JavaScript)
└── README.md        # Project documentation
```

## Learning Outcomes

By exploring the labs, learners can practice:

- Understanding intelligent agents and PEAS.
- Evaluating propositional logic and distance heuristics.
- Representing facts and applying rule-based inference.
- Comparing BFS and DFS traversal.
- Understanding instance-based classification with k-NN.
- Exploring a neuron's weighted sum and sigmoid activation.
- Calculating common classification evaluation metrics.
- Explaining the design, behavior, and limitations of an AI demonstration.

## Limitations & Notes

- The demonstrations use small, illustrative examples; they are intended for learning rather than production use.
- The k-NN dataset and other sample values are embedded in the front-end code.
- The rubric checklist is a planning aid, not a guarantee of assessment marks.
- Results and explanations should be verified and customized before academic submission.

## Future Improvements

Potential next steps include:

- Add separate modules and reusable source files as the project grows.
- Add more search strategies, datasets, and machine-learning demonstrations.
- Include step-by-step algorithm traces and additional test cases.
- Add accessibility improvements and automated testing.
- Publish the application with GitHub Pages.

## Contributing

Contributions and educational improvements are welcome. For substantial changes, create a feature branch and submit a pull request with a clear description of the update.

## License

No license has been specified yet. All rights and reuse permissions should be confirmed by the repository owner before redistribution.
