# AITestCaseGeneration

Project Overview:
This project demonstrates an AI assisted approach to game quality assurance by generating test cases for the major features of flappy bird game.
The main goal of this project is to show how AI tools can help check and imporve test coverage and identify gameplay risks early in the QA process.
The project simulates a real-world QA workflow, including test case design, coverage analysis, test planning, and reporting.

Objectives
- Automate the creation of functional, negative, and edge-case test cases for game mechanics.
- Apply QA fundamentals such as expected vs actual behavior, boundary testing, and risk analysis.
- Use AI-driven analysis to evaluate test coverage and identify potential gaps.
- Produce clear, structured QA documentation similar to industry standards.


Game Under Test
Flappy Bird (browser/desktop version)

Features Covered:
- Player flap action
- Gravity system
- Collision with pipes
- Collision with ground (planned extension)
- Scoring system (planned extension)
- Pipe generation (planned extension)

AI Techniques Used
- Prompt engineering for structured outputs
- AI-assisted test case generation
- Self-validation for test coverage analysis
- Structured formatting using JSON and tabular schemas


QA Concepts Applied
- Functional Testing
- Negative Testing
- Edge and Boundary Testing
- Test Coverage Analysis
- Risk Identification
- Test Planning & Documentation
- Expected vs Actual Behavior Analysis

Project structure
AI-Test-Case-Generator-FlappyBird/
│
├── Feature-List/
|   ├── flappybird_features.txt
│   └── Feature1-Flap_Action.txt
│
├── Prompts/
│   ├── testcase_prompt.txt
│
│
├── Test-Cases/
|   └── coverage_validation_prompt.txt
│   ├── TC_Feature1-FlapAction.json
│   ├── TC_Feature2-Gravity.json
│   ├── TC_Feature3-PipeCollision.json
│
├── Outputs/
│   └── FlappyBird_Coverage_Analysis.txt
│
├── Documentation/
│   ├── test_case_schema.json
│   └── TestPlan.txt
|   ├──TestSummary.text
│
└── README.md
