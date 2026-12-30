# Construction Plan

## Project
College FAQ Helper

## Goal
Build a web application that answers students' questions using the approved college FAQ.

## Build Order

| Order | Unit | Work | Requirement |
|---|---|---|---|
| 1 | U1 | Web page, input validation and health page | R1, R6 |
| 2 | U2 | Find the correct FAQ section | R2 |
| 3 | U3 | Generate an AI answer using only the FAQ section | R2, R5 |
| 4 | U4 | Handle unknown questions and AI failure | R3, R4 |

## Bolt Workflow
1. Plan the unit.
2. Build the required feature.
3. Test the feature.
4. Review the changes.
5. Commit and save the work.

## Dependencies
- U2 starts after U1 passes its tests.
- U3 starts after U2 passes its tests.
- U4 starts after U3 passes its tests.

## Review
Each unit must pass its tests before moving to the next unit.

**Approved by:** ____________  
**Date:** ____________