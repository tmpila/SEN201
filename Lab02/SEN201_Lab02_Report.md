# SEN 201 Lab 2: Software Processes, Assessment and Process Metrics
 
**Name:** Pila Mark Terungwa\
**Matric Number:** 2025/1/102648SW
 
## 1. Objectives and Tools
 
**Objectives**
- Match software process models to project characteristics.
- Assess process maturity and plan an improvement.
- Calculate and interpret process metrics.
 
**Tools:** Laptop, Microsoft Word, Git and GitHub (github.com/tmpila/SEN201, **tag: lab-02**).
 
## 2. Exercise 1: Process Model Selection Matrix
 
| Project Profile | Recommended Model | Requirement Stability | Risk and Cadence | Justification |
|---|---|---|---|---|
| Medical infusion control | **Spiral** | Fairly stable | Very high risk; iterative risk cycles with validated releases | Safety hazards are analysed and reduced in each cycle before building further. |
| University portal | **Agile (Scrum)** | Changing | Moderate risk; 2–4 week sprints | Services can evolve through regular user feedback. |
| AI-assisted grading prototype | **Prototyping** | Unclear | High uncertainty; early, frequent demos | Stakeholders can try ideas early and clarify what they need. |
| Government tax module | **Waterfall** | Fixed scope | Low to moderate risk; one planned release | Sequential stages and documentation suit a well-defined scope. |
 
## 3. Exercise 2: Process Maturity Assessment
 
**Scenario:** The team relies on heroic individual effort, has no coding standards, does no root cause analysis and ships late builds without formal reviews.
 
**Rating: Level 1 (Initial).** Success depends on individuals rather than a repeatable process.
 
**Roadmap to Level 2 (Repeatable, called "Managed" in CMMI)**
 
1. **Plan and Track:** Record requirements, estimate tasks, assign owners and review progress weekly.
2. **Control Changes:** Use Git, manage requirement changes and keep repeatable, tagged builds.
3. **Assure Quality:** Adopt coding standards, review code before merging and log every defect.
 
 
## 4. Exercise 3: Process Metrics
 
**Data:** 40 total defects (28 found internally, 12 found by users); 160 person-hours coding; 48 person-hours fixing.
 
**Defect Removal Efficiency (DRE)**
 
DRE = (Defects found before release ÷ Total defects) × 100
 
DRE = (28 ÷ 40) × 100 = **70%**
 
**Rework Ratio**
 
Total effort = 160 + 48 = **208 person-hours**
 
Rework Ratio = (Rework effort ÷ Total effort) × 100
 
Rework Ratio = (48 ÷ 208) × 100 = **23.1%**
 
**Interpretation:** A DRE of **70%** means **30%** of defects escaped to users, so testing and reviews need to improve. A Rework Ratio of **23.1%** means too much effort goes into fixing rather than building.
 
## 5. Reflection on Engineering Trade-offs
 
The main trade-off is between rigour and responsiveness. The Spiral model adds risk analysis in every cycle, which suits safety-critical medical software but costs more time, effort and documentation. Agile responds to change faster, but formal risk control must be added deliberately. The metrics show the same tension: early reviews and standards increase effort in the short term, but over time they should catch more defects before release, improving the **70% DRE** and lowering the **23.1% Rework Ratio**. This moves the team away from heroic effort and toward predictable quality.
