# Week 19 – Prompt Versioning Using a Prompt Registry

## Aim

To implement prompt versioning using a prompt registry in Python. The program stores different versions of system prompts and user prompts and loads the selected versions based on user input.

## Objectives

- Create a prompt registry.
- Store multiple versions of system prompts.
- Store multiple versions of user prompts.
- Load prompts dynamically using a Python function.
- Accept user input to select prompt versions.
- Display the selected prompts.

## Technologies Used

- Python 3.14.0
- Visual Studio Code
- Python pathlib module
- Virtual Environment

## Project Structure

```text
week19/
│
├── .venv/
├── main.py
├── requirements.txt
├── README.md
│
└── prompt_registry/
    ├── system/
    │   ├── v1.txt
    │   └── v2.txt
    │
    └── user/
        ├── v1.txt
        └── v2.txt
```

## Implementation Steps

### Step 1: Import Required Library

Import the Path class from the pathlib module to handle file and directory operations.

### Step 2: Create Prompt Registry

Create the `prompt_registry` directory with separate folders for system and user prompts.

### Step 3: Define System Prompt Versions

Two system prompt versions are created:

- **System v1:** Explains concepts in simple language.
- **System v2:** Provides a definition, real-world example, Python code, output, and interview questions.

### Step 4: Store System Prompts

Save both system prompt versions as text files inside the system folder.

### Step 5: Define User Prompt Versions

Two user prompt versions are created:

- **User v1:** Explain the given topic.
- **User v2:** Explain the given topic for a beginner with a practical example.

### Step 6: Store User Prompts

Save both user prompt versions as text files inside the user folder.

### Step 7: Define Prompt Loader

Create a function named `load_prompt()` to load the selected prompt version from the registry.

### Step 8: Accept User Inputs

Accept the following inputs:

- Topic
- System prompt version (v1/v2)
- User prompt version (v1/v2)

### Step 9: Load Selected Prompts

Load the selected system and user prompt versions. Replace the `{topic}` placeholder with the entered topic.

### Step 10: Display Final Prompts

Display the selected system prompt, user prompt, and their respective version numbers.

## Execution

### Create Virtual Environment

```powershell
py -m venv .venv
```

### Activate Virtual Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### Run the Program

```powershell
python main.py
```

## Test Cases

### Test Case 1

| Input | Value |
|---|---|
| Topic | Machine Learning |
| System Version | v1 |
| User Version | v1 |

**Expected Result:** Display the simple system prompt and the user prompt `Explain Machine Learning.`

### Test Case 2

| Input | Value |
|---|---|
| Topic | Python Functions |
| System Version | v2 |
| User Version | v2 |

**Expected Result:** Display the detailed system prompt and the user prompt asking for a beginner-friendly explanation with a practical example.

## Result

The prompt versioning program was successfully implemented and executed. Different versions of system and user prompts were stored in a prompt registry and loaded dynamically based on user input.

## Conclusion

This experiment demonstrates prompt versioning using Python. It helps organize, maintain, reuse, and select different prompt versions efficiently using a centralized prompt registry.
