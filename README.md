 # Task 03 – Prompting for Task Automation

## Task Description
This task demonstrates how prompting can be used to automate
the conversion of bullet-point notes into structured JSON format.

---

## Prompt Used
You are an AI assistant that converts bullet-point notes into structured JSON.

Rules:
- Identify the main topic as "title"
- Convert each bullet point into an item in a list called "points"
- Keep the wording clear and concise
- Output only valid JSON

---

## Input and Output Examples

### Example 1
Input:
Topic: Data Science  
- Uses data to find insights  
- Involves statistics and programming  
- Helps in decision making  

Output:
```json
{
  "title": "Data Science",
  "points": [
    "Uses data to find insights",
    "Involves statistics and programming",
    "Helps in decision making"
  ]
}
---

### Example 2
Input:
Topic: GitHub  
- Platform for code hosting  
- Uses Git for version control  
- Helps in collaboration  

Output:
```json
{
  "title": "GitHub",
  "points": [
    "Platform for code hosting",
    "Uses Git for version control",
    "Helps in collaboration"
  ]
}
---

### Example 3
Input:
Topic: Internship  
- Helps gain real-world experience  
- Improves technical skills  
- Builds professional network  

Output:
```json
{
  "title": "Internship",
  "points": [
    "Helps gain real-world experience",
    "Improves technical skills",
    "Builds professional network"
  ]
}
reflection
Initially, the prompt produced unstructured responses. After clearly defining rules and output format, the responses became consistent, accurate, and easy to use for automation.
