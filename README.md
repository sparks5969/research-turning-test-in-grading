# A Turing Test for Academic Evaluation

**Detection, Grades, and Student Satisfaction in a Field Experiment**

Roman Sheremeta, Scott Shane, Sining Wang, Heyu Xiong  
Weatherhead School of Management, Case Western Reserve University

---

## Overview

This repository accompanies the paper *"A Turing Test for Academic Evaluation: Detection, Grades, and Student Satisfaction in a Field Experiment"* (Wang et al., April 2026). The paper asks whether AI-generated grading is behaviorally indistinguishable from human grading — applying the Turing test logic to evaluative authority in education.

**SSRN preprint:** https://ssrn.com/abstract=6555857

## Research Questions

1. Can students identify whether their grader was AI or human at rates exceeding chance?
2. When detection fails, what drives satisfaction — the grader's actual identity, the grade received, or the grader the student *believes* they had?

## Design

- Semester-long field experiment across two undergraduate economics courses (ECON 311, ECON 369)
- Students completed **24 essay assignments**, each randomly graded by one of **3 AI systems** or one of **3 human TAs**, under blinded conditions
- After receiving grades and written feedback, students reported satisfaction (SEEQ items) and guessed whether their grader was AI or human

## Key Findings

- **Students cannot detect grader type above chance** (52.1% accuracy; *p* = 0.229, two-sided binomial test)
- Neither the grade received nor any observable feature predicts students' guesses
- Human graders produced higher satisfaction in a naive comparison — but this gap decomposes entirely into:
  - **The grade received** (human TAs assigned higher grades)
  - **Students' beliefs** about who graded them
- Once grade and perceived identity are controlled, **actual grader identity has no independent effect on satisfaction**
- The grade–satisfaction slope is identical across AI and human graders

**Conclusion:** AI evaluation is not merely undetected — it is *functionally equivalent* to human evaluation in the eyes of those being evaluated.

## Repository Structure

```
TuringTestGrading.pdf   # Working paper
shared_data/            # Data used in the analysis
```

## Contact

Sining Wang — sxw924@case.edu
