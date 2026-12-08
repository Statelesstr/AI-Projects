<!-- Building AI final project template by Reaktor Innovations and the University of Helsinki. -->

# Virtual Educator: One Curriculum, Personal Learning Paths

Final project for the Building AI course

## Summary

Virtual Educator helps students follow the same national curriculum at their own pace. It uses quiz results to recommend the next lesson or exercise. The first prototype focuses on ratio and proportion in Grade 6 mathematics.

## Background

In a typical classroom, the teacher introduces the same topic to everyone on the same day. Yet some students are ready to move on while others still need help with a prerequisite. The same problem can recur in every unit, and a uniform homework assignment may do little to close the gap.

My motivation is to rethink how we use school time and screen time. I want teachers to spend less time repeating the same explanation to the whole class and more time helping students who need them. Over time, this could also leave more room during the school day for sports, arts, collaboration, and personal development.

## How is it used?

A teacher sets the curriculum milestones and divides the school year into four learning periods. Each student starts with a short diagnostic quiz and receives one task at a time: watch a short explanation, solve a few problems, or complete an offline activity. The system estimates which skills need more practice and adjusts the next task. The first prototype covers one unit, not a full school year.

At school, teachers can use the results to decide which students need individual or small-group support. At home, each task has a clear stopping point, and families can see what their child is working on. Teachers can review or override any recommendation.

## Data sources and AI methods

| Data source | How it is used |
| --- | --- |
| National curriculum | Defines required topics, prerequisites, and milestones. |
| Teacher-reviewed exercises | Provides practice questions tagged by topic and difficulty. |
| Diagnostic and practice responses | Records recent answers, attempts, and hint use. The prototype uses synthetic student records, not real children's data. |

A **logistic regression** model estimates how likely a student is to answer the next question on a topic correctly. It uses recent accuracy, hint use, and performance on prerequisites. For example, a student who handles fractions well but struggles with ratios would get a short exercise on equivalent ratios rather than repeat the entire fractions unit.

A separate, rule-based scheduler checks prerequisites, curriculum deadlines, and limits on study time. The model recommends what to practise next; the scheduler keeps the student on track to cover the required topics.

## Challenges

A model can mistake a reading difficulty, a guess, or an unfamiliar question format for a gap in understanding. Unequal access to devices or the internet could widen existing gaps, so students need offline options. The system would collect only the data needed for learning and restrict who can access it. It would not replace teachers, grade students for high-stakes decisions, or claim that more time on a screen leads to better learning.

## What next?

Build a prototype for one Grade 6 mathematics unit and compare its recommendations with a fixed sequence of exercises. Synthetic data can demonstrate how the system behaves. A later, supervised pilot could test whether students learn more, retain it longer, or reach the same goal with less screen time. If the results are promising, expand to a full subject across four periods before adding more subjects.

To move beyond the prototype, I would need a maths teacher to review the exercises and recommendations, someone with Python and machine-learning skills to build and evaluate the model, and a partner school to run a supervised pilot.

## Acknowledgments

- Reaktor Innovations and the University of Helsinki for the *Building AI* course and its final project template.
- The idea was inspired by the challenge of teaching students who share the same curriculum but need different kinds of support.
- No third-party code, images, or datasets are included in this proposal. Any materials used in the prototype will be credited with their authors and applicable licences.
