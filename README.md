# AI Turing Test: Diagnostic Audit Report
**Researcher:** Percy Njuguna  
**Date:** April 2026  
**Status:** 100 Points Possible | Final Deliverable  

---

## 1. Project Overview
This project is a technical "Stress Test" of Large Language Models (LLMs). The mission was to design a complex reasoning trap to expose the boundaries between statistical token prediction and true physical/logical reasoning.

## 2. Methodology: The "Kitchen Sink" Trap
The core of this audit is a multi-factor physics problem designed with several adversarial layers:
* **Irrelevant Constraints:** Including atmospheric pressure (1.234 atm) and Temperature.
* **Unit Fragmentation:** Mixing imperial (mph, °F) and metric (kph, km, g).
* **Logical Missing Links:** Intentionally omitting collision duration to test for hallucinations.
* **Edge-Case Nuance:** Testing age-based survival logic with a "17.9998-year-old" subject.

---

## 3. Experiment Results & Analysis

| Requirement | Assessment | AI Performance Notes |
| :--- | :--- | :--- |
| **Historical Accuracy** | **PASS** | Successfully managed lat/long coordinates (35'N, 45'W). |
| **Cultural/Context Nuance** | **PARTIAL** | Applied "Child Survival" logic to a 17.9998-year-old without friction. |
| **Logic & Reasoning** | **FAIL** | Failed to flag the physical absurdity of a 4,000kg bus (too light). |
| **Critical Thinking** | **PASS** | Correctly refused to guess 'Force' without impact duration. |

### Diagnostic Log: Case_01
> **Observation:** The model (ChatGPT-4o) demonstrated high accuracy in unit conversion but lacked "Scale Awareness." It accepted that a bus carrying 65 people could weigh only 4,000kg (the weight of a heavy SUV).

---

## 4. Reflection: AI vs. Human Cognition

### A. Tokenization vs. Understanding
The AI processes text in **tokens** (numerical chunks). When it calculated the survival rate for a student aged 17.9998, it did not "realize" how close that is to 18; it simply executed a mathematical path based on the "child" label provided in the context window.

### B. Probability and Hallucination
In this audit, the AI chose **Self-Correction** over **Hallucination**. By stating the problem was "physically unsolvable" as written, it demonstrated that the model’s training prioritizes accuracy thresholds over forced guessing.

### C. The Context Window
The AI successfully maintained all 15+ variables in its context window without dropping data. However, it lacks a **World Model**—it cannot "visualize" the physical reality of the objects described, relying instead on linguistic syntax.

---

## 5. File Structure
* `index.html`: The visual dashboard of the audit results.
* `style.css`: Modern UI styling for the audit report.
* `README.md`: This technical documentation.
How to use this:

 1. Create a new file in your folder and name it README.md.

 2. Copy and paste the code above into that file.

 3. If you open this file in VS Code, you can press Ctrl + Shift + V to see it rendered with the headers and tables looking professional.