# SEN 201 Lab 2: Software Processes, Assessment and Process Metrics

**Name:** Pila Mark Terungwa  
**Matric Number:** 2025/1/[Please complete your matric number]  

## Objectives
To match software process models to projects, assess process maturity, and calculate and interpret process metrics.

## Tools and Environment
- Laptop
- Microsoft Word
- Git repository
- Version control: github.com/tmpila/SEN201, tag `lab-02`

---

## Exercise 1: Process Model Selection Matrix

| Project Profile | Recommended Model | Requirement Stability | Risk and Cadence | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **(a) Medical infusion control** | Spiral | Fairly stable; strict safety requirements | Very high risk; release only after validation | Each cycle analyses and reduces risk before moving on, ensuring strict safety compliance. |
| **(b) University portal** | Agile (Scrum) | Changing / Evolving | Moderate risk; every 2–4 weeks | Services can be added and improved continuously based on direct user feedback. |
| **(c) AI-assisted grading prototype** | Prototyping | Unclear / Ambiguous | High uncertainty; quick, repeated demos | Stakeholders see a working model early, allowing them to clarify requirements and reduce ambiguity. |
| **(d) Government tax module** | Waterfall | Fixed | Low to moderate risk; one planned release | Clear, fixed scope suits sequential stages and strict regulatory documentation. |

---

## Exercise 2: Process Maturity Assessment and Roadmap

**Initial Rating:** Level 1 (Initial)  
Success currently depends on heroic individual effort. Coding standards are undocumented, root causes of defects are rarely analysed, formal reviews are absent, and builds are frequently shipped late.

**Three-Step Roadmap to Level 2 (Repeatable):**
1. **Plan and Track:** Document requirements, estimate tasks, assign clear owners, and check progress weekly to make the process repeatable.
2. **Control Changes:** Use Git for version control, formally manage requirement changes, and ensure builds are repeatable and traceable.
3. **Assure Quality:** Write and enforce coding standards, require peer code reviews before merging, and log every defect for basic tracking.

---

## Exercise 3: Process Metrics

### 1. Defect Removal Efficiency (DRE)

**Formula:** DRE = (Defects found before release ÷ Total defects) × 100

**Calculation:** DRE = (28 ÷ 40) × 100 = **70%**

### 2. Rework Ratio

**Formula:** Rework Ratio = (Rework effort ÷ Total effort) × 100

**Total effort:** 160 (coding) + 48 (fixing) = 208 person-hours

**Calculation:** Rework Ratio = (48 ÷ 208) × 100 ≈ **23.1%**

---

## Reflection on Engineering Trade-offs

Model choice trades *rigour* against *responsiveness*. For example, the Spiral model suits the medical software because each cycle analyses and reduces risk, improving safety, but this comes at the cost of more time, effort, and documentation compared to Agile, which delivers faster with less formal risk control. 

This same tension appears in the metrics and maturity assessment. Raising the DRE (currently 70%) means investing earlier in reviews and static analysis. While this effort initially looks like "overhead," it ultimately reduces the 23.1% rework ratio by catching defects before they escape. Likewise, moving from Level 1 to Level 2 adds process discipline (planning, change control, coding standards) that may slow down individual work in the short term, but it removes the dependence on "heroic" effort and makes delivery predictable. The core engineering trade-off is therefore **short-term speed versus long-term quality and repeatability**.
