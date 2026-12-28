# Testing

Use a test class and made-up content. Never post to a real class.

## Checks without a Google account

| Check | Expected result |
| --- | --- |
| Open the [calculator](https://www.mathcelebrity.com/widget/google-classroom) signed out | The calculator appears without a sign-in |
| Solve `3x+7=22` | The steps reach `3x = 15` and `x = 5` |
| Enter text that is not a problem | A message with a link to the main solver |
| Use a window 320 pixels wide | No sideways scrolling |
| Use the keyboard only | Every control can be reached, and the focus is visible |
| Block the clipboard | The address is selected, with a hint to press Ctrl+C |
| Turn JavaScript off | The share link and the link to the main solver work |
| Look at the network requests | No request to Google before the share link is selected |

## Checks with Google test accounts

You need a test teacher, a test student and a sandbox class.

1. As the teacher, share the calculator as a material.
2. Share one calculator as an assignment.
3. Share by question, by announcement and by copied link.
4. As the student, signed out of MathCelebrity, open each link and solve `3x+7=22`.
5. Repeat on a Chromebook, an iPhone or iPad, and an Android phone.

The [changelog](../CHANGELOG.md) says which of these checks have been done.
