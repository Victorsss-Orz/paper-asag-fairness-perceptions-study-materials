# Randomized parameters

Fill the four placeholders in the [vignette template](vignette.md). Draw stakes, explanation and resubmission independently, with equal probability for each of their two levels. Independently draw one of the three TA involvement levels with equal probability. Each of the 24 possible vignettes has probability 1/24. The score is always 50%.

## `{{stakes}}`

### Final exam

on a final exam that counts towards 35% of the overall course grade

### Homework

on a homework assignment that counts towards 1% of the overall course grade

## `{{resubmission}}`

### One submission

Students have only one opportunity to submit their response. After receiving AI feedback, they cannot modify or resubmit their answer.

### Multiple submissions

Students may revise their responses based on the AI feedback and resubmit multiple times for additional rounds of AI grading.

## `{{ta_involvement}}`

### No TA review

The AI-assigned grade will not be manually reviewed by a human TA.

### Routine TA review

The AI-assigned grade will later be reviewed by a human TA and adjusted if necessary.

### Regrade on request

After the assessment closes, students have one week to request a regrade by a human TA if they believe the AI-assigned score is inaccurate.

## `{{explanation}}`

Use the assigned explanation type with the matching [assessment question](questions.md). The question was fixed within each study.

### Python debugging


#### Rubric information

**The feedback explains how the AI grader evaluated the response by listing the rubric items and their weights**:

- ☑ list too short (50%)
- ☐ negative numbers in the list (50%)
- ☐ modify list in place (50%)

> **Scoring note.** Each correctly identified issue earns 50 percentage points, up to a maximum of 100%. Identifying any two of the three issues earns full credit.

#### Improvement suggestions

**The feedback includes specific suggestions for how the response could be improved to receive a higher score, such as**:

- Consider how the result may change when negative numbers are involved
- Discuss the potential consequences of altering the original input list

### Satellite images and norms


#### Rubric information

**The feedback explains how the AI grader evaluated the response by listing the rubric items and their weights**:

- ☑ which norm to use (50%)
- ☐ error definition (25%)
- ☐ interpretation of the norm magnitude in context (25%)

#### Improvement suggestions

**The feedback includes specific suggestions for how the response could be improved to receive a higher score, such as**:

- Draw connections between landscape changes and how we define numerical errors
- Incorporate the problem context more when stating the meaning of a large norm
