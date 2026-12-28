# SEN 201 LAB 2: SOFTWARE PROCESSES, ASSESSMENT AND PROCESS METRICS

**Name:** Pila Mark Terungwa  
**Matric Number:** 2025/1/102648SW  
**Course:** SEN 201

## 1. Objectives

To match software process models to projects, assess process maturity, and calculate and interpret process metrics.

## 2. Tools and Environment

- Laptop
- Microsoft Word
- Git and GitHub

## 3. Exercise 1: Process Model Selection Matrix

| Project | Model | Requirement Stability | Risk and Cadence | Justification |
|---|---|---|---|---|
| Medical infusion control | Spiral | Fairly stable; strict safety requirements | Very high risk; release after validation | Analyses and reduces risks at each cycle. |
| University portal | Agile (Scrum) | Changing | Moderate risk; every 2–4 weeks | Services can be improved using user feedback. |
| AI-assisted grading prototype | Prototyping | Unclear | High uncertainty; repeated demos | Helps stakeholders clarify requirements. |
| Government tax module | Waterfall | Fixed | Low to moderate risk; planned release | Clear scope suits sequential development. |

## 4. Exercise 2: Process Maturity Assessment and Roadmap

**Initial Rating:** Level 1 (Initial).

The organisation depends on individual effort, lacks documented coding standards and formal reviews, rarely analyses root causes, and experiences late builds.

**Three-step roadmap to Level 2 (Managed):**

1. **Plan and track:** Document requirements, estimate tasks, assign owners and check progress weekly.
2. **Control changes:** Use Git, manage requirement changes and maintain repeatable builds.
3. **Assure quality:** Write coding standards, review code before merging and log every defect.

## 5. Exercise 3: Process Metrics

**Defect Removal Efficiency (DRE)**

DRE = 28 ÷ 40 × 100 = **70%**

**Rework Ratio**

Rework Ratio = 48 ÷ (160 + 48) × 100 = **23.1%**

**Interpretation:**

A DRE of 70% means 30% of defects reached users. A rework ratio of 23.1% means nearly a quarter of the total effort was spent on rework.

## 6. Reflection on Engineering Trade-offs

Spiral suits medical software because it checks risks at each cycle, improving safety. The trade-off is more time, cost and documentation than Agile, which delivers faster but has less formal risk control.

## 7. Version Control

- **Repository:** SEN201
- **Lab folder:** Lab02
- **Version control tool:** Git and GitHub
- **Commit message:** Add SEN201 Lab 2 report
- **Lab tag:** lab-02
