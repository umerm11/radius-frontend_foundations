# Task 2: Colors, Typography and Styling Architecture

## 

Difference between `em` and `rem`:  
`em` is relative to the font-size of the parent element, while `rem` is relative to the root (html) font-size.

Why tokens are named by role:  
Tokens are named by role (e.g. --color-primary) instead of by value so that the design system stays flexible, you can change the actual color later without renaming the token everywhere it is used.