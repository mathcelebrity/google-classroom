# Notes on a native Google Classroom add-on

This is a design note. No add-on exists, and none is promised. Sharing by link needs nothing on this page.

An add-on shows content inside Google Classroom, in an attachment that a teacher adds to classwork. Google describes it in [Classroom add-ons](https://developers.google.com/workspace/classroom/add-ons) and in the [teacher and student journeys](https://developers.google.com/workspace/classroom/add-ons/get-started/user-journeys).

## Questions to answer first

| Topic | What to find out |
| --- | --- |
| Eligibility | Which Google Workspace for Education editions let teachers use add-ons |
| Installation | How a district administrator allows and installs an add-on |
| Marketplace | The review steps, the time they take and the documents they need |
| OAuth scopes | The smallest set for a content-only attachment, and the review each scope needs |
| Frames | Which pages Google opens in a frame, and what our site must allow |
| Mobile | What students see in the Android, iPhone and iPad apps |
| Upkeep | Yearly reviews, support and changes in Google's programming interface |

## Order of work, if it goes ahead

1. A content-only attachment. The teacher picks a calculator, and students see the existing solver.
2. Graded activities and sending grades back, as a separate decision with its own privacy review.

Signing in to MathCelebrity with Google does not give access to Classroom data. That would need its own permission from the user and, in many schools, from the administrator.
