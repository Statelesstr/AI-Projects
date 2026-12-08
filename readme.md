# Virtual Educator: One Curriculum, Personal Learning Paths

## 1. Your idea in a nutshell

Virtual Educator is an AI-assisted learning system for students who have completed their first four or five years of school. It turns a shared national curriculum into a personalized plan across four learning periods. The first prototype would focus on ratio and proportion in Grade 6 mathematics.

## 2. Background

In a typical classroom, the teacher introduces the same topic to everyone on the same day. Yet some students are ready to move on while others still need help with a prerequisite. The same problem can recur in every unit, and a uniform homework assignment may do little to close the gap.

My motivation is to rethink how we use school time and screen time. I want teachers to spend less time repeating the same explanation to the whole class and more time helping students who need them. Over time, this could also leave more room during the school day for sports, arts, collaboration, and personal development.

## 3. Data and AI techniques

The system would use the national curriculum and its deadlines, a bank of teacher-reviewed exercises tagged by topic and difficulty, and a short diagnostic quiz. As students work, it would record their answers, recent attempts, and use of hints. The prototype would use synthetic student records, not real children’s data.

A logistic regression model would estimate the probability that a student will answer the next question on a topic correctly, based on signals such as recent accuracy, hint use, and performance on prerequisites. If the student consistently answers fraction questions correctly but struggles with ratios, the system might recommend a short exercise on equivalent ratios rather than repeat the whole fractions unit.

A separate scheduling component would make sure the recommended tasks respect prerequisites, cover required topics by the end of each period, and fit within teacher-set time limits. The AI helps decide what a student needs next; it does not decide what the student can skip. A small demo could show two students starting with the same quiz and receiving different next tasks.

## 4. How is it used?

A teacher sets curriculum milestones and reviews the suggested plan. Students get one short task at a time, such as watching an explanation, solving a problem, or completing an offline activity. At school, teachers can use the results to decide whom to help individually or group together. Families can see what the student is working on without having to interpret a stream of scores. Teachers can override any recommendation.

## 5. Challenges

A model can mistake a reading difficulty, a guess, or an unfamiliar question format for a gap in understanding. Unequal access to devices or the internet could widen existing gaps, so students need offline options. The system would collect only the data needed for learning and restrict who can access it. It would not replace teachers, grade students for high-stakes decisions, or claim that more time on a screen leads to better learning.

## 6. What next?

Build a prototype for one Grade 6 mathematics unit and compare its recommendations with a fixed sequence of exercises. Synthetic data can demonstrate how the system behaves. A later, supervised pilot could test whether students learn more, retain it longer, or reach the same goal with less screen time. If the results are promising, expand to a full subject across four periods before adding more subjects.

## 7. Acknowledgments

This proposal was inspired by a recurring classroom problem: students are expected to meet the same goals, but they may need different routes to get there. It follows the *Building AI* course’s “Your AI Idea” format. Any curriculum documents, datasets, educational resources, or open-source code used in the prototype would be credited in the project README.
