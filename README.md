# MathCelebrity for Google Classroom

Share the [MathCelebrity](https://www.mathcelebrity.com) math solver with your class as a link in Google Classroom. Students open the link, type a problem or use the scientific keyboard, and see the answer with step-by-step work.

Students need no MathCelebrity account. There is nothing to install, and no LTI setup.

**[Share the solver to Google Classroom](https://classroom.google.com/share?url=https%3A%2F%2Fwww.mathcelebrity.com%2Fsolver-widget.php)** or **[try it first](https://www.mathcelebrity.com/solver-widget.php)**

## Add MathCelebrity to your class

1. Open the [share link](https://classroom.google.com/share?url=https%3A%2F%2Fwww.mathcelebrity.com%2Fsolver-widget.php) and sign in to Google if asked.
2. Choose your class, then choose to create a **material**. A material stays on the Classwork page, so students can come back to it.
3. Name it **MathCelebrity Calculator**, add a topic if you like, and post it.

### Or paste the link yourself

1. Copy this link:

   ```text
   https://www.mathcelebrity.com/solver-widget.php
   ```

2. In Google Classroom, open your class and select **Classwork > Create > Material**.
3. Enter a title, attach the link, and post it.

You can attach the same link to an assignment, a question or an announcement.

To check that it works, open the link and solve `3x+7=22`. The answer is `x = 5`, with the steps shown.

## What to expect

- The link opens MathCelebrity. The solver does not appear inside Google Classroom.
- Grades, rosters and assignments do not sync.
- The solver shows full solutions, so do not count on it for tests or graded work where students should not see answers.

## Add a share button to your own page

This uses [Google's Classroom share button](https://developers.google.com/workspace/classroom/guides/sharebutton):

```html
<div class="g-sharetoclassroom"
     data-size="32"
     data-url="https://www.mathcelebrity.com/solver-widget.php"></div>
<script src="https://apis.google.com/js/platform.js" async defer></script>
```

| Attribute | What it does |
| --- | --- |
| `data-url` | The link to share. Required. Always write the full address. |
| `data-size` | Button size in pixels, from 32 to 96 |
| `data-theme` | `classic`, `dark` or `light` |
| `data-itemtype` | `material`, `assignment`, `question` or `announcement` |

Google's script loads from `apis.google.com`. If your site asks visitors for consent, load it only after they agree. Keep a plain link beside the button for networks that block the script.

## Privacy

Problems that students solve are sent to MathCelebrity, which records the problem with the time, device information and IP address. See the [privacy policy](https://www.mathcelebrity.com/privacy.php).

Sharing the link gives MathCelebrity no access to your Google Classroom, including class names, rosters and grades. Students should not type personal information into the problem box. Your school decides whether the solver meets its own privacy requirements.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The share page does not open | [Paste the link yourself](#or-paste-the-link-yourself). Your school may limit Classroom or pop-ups. |
| Students cannot open the solver | Ask your school to allow `https://www.mathcelebrity.com`. |
| Students see a link instead of a solution | Follow the link to solve the problem on MathCelebrity.com. |

## Support

Report a problem or suggest a change in [GitHub Issues](https://github.com/mathcelebrity/google-classroom/issues). Include your browser and device. Leave out student information.

## Related

- [MathCelebrity widget](https://github.com/mathcelebrity/widget), for putting the solver on a website
- [MathCelebrity Math Assistant for Moodle](https://github.com/mathcelebrity/moodle)
- [API documentation](https://www.mathcelebrity.com/apidocs.php), for building your own app

Google Classroom is a trademark of Google LLC. MathCelebrity is not endorsed by or affiliated with Google.
