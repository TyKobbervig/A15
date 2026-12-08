# Week 15 - Forms & Input Systems

## Overview

This week I added a form that allows users to create a PB&J sandwich order. The form collects structured input and uses that information to provide customized feedback after submission.

## Form Features

- Text input for the user's name
- Dropdown menu for jelly flavor selection
- Checkbox for extra peanut butter
- Submit button
- Input validation
- User feedback after submission

## Validation and Feedback

The form checks that a name has been entered before allowing the order to be processed. After submission, the application displays a personalized confirmation message that includes the selected options.

## Reflection

**How does collecting user input change what your application can do?**

Collecting user input allows the application to respond differently based on information provided by each user. Instead of only displaying information, the website can now gather data, process it, and provide personalized feedback. This makes the application more interactive and useful.

## Instructor Comments/Feedback

> [!WARNING]
> **DO NOT combine multiple weekly assignments in one folder or overwrite an earlier assignment again. Every week must remain in its own separate folder or clearly preserved snapshot. Separate submissions are required so the work completed for each week can be evaluated as it existed at that point in the course. Combining or replacing earlier files obscures the original evidence and makes accurate grading depend on recovering Git history, which may not always be available.**

### A12 — Performance & Efficiency (November 8 snapshot)

#### Quality Work

- Building the user-card markup before updating the page reduces repeated DOM updates. Your performance note clearly explains the change and its benefit.
- The cooking tip, main-page counter, and user display continued to work in checks of this snapshot.

#### Suggested Improvements

- Fix the Recipes-page counter: its display IDs do not match those used by the shared JavaScript, so its buttons do not update the displayed count.

### A13 — Security & Reliability (November 15 snapshot)

#### Quality Work

- The application checks API response status and supplies fallback values for missing user information.
- Your reflection explains how considering possible failures changed your approach.

#### Suggested Improvements

- Add a short reliability note connecting an identified issue and its safeguard to browser security, such as API trust boundaries.
- Avoid inserting external API values directly into `innerHTML`; use safe text output for those values.
- Correct the Recipes-page counter so it displays count changes.

### A14 — UX & Refinement (November 22 snapshot)

#### Quality Work

- Clear counter instructions and more descriptive feedback make the main-page interactions easier to understand.
- The updated visual styling and reflection explain and demonstrate intentional usability improvements.

#### Suggested Improvements

- Make the Recipes-page counter update its displayed count so the interaction behaves consistently across pages.

### A15 — Forms & Input Systems (November 25 snapshot)

#### Quality Work

- The form collects a name, jelly choice, and extra-peanut-butter selection, then displays a personalized confirmation.
- Whitespace-only names receive clear feedback, and the reflection explains how user input expands the application's behavior.

#### Suggested Improvements

- Close the `p` rule before the form styles in `styles.css` so the form and feedback styles apply as intended.
- Correct the existing Recipes-page counter so its display updates when the buttons are used.
