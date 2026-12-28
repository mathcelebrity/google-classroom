# MathCelebrity for Google Classroom

Share the [MathCelebrity](https://www.mathcelebrity.com) math calculator with your class as a link in Google Classroom. Students open the link, type a problem or use the scientific keyboard, and see the answer with each step.

Students need no MathCelebrity account. There is nothing to install, and no LTI setup.

**[Share the calculator to Google Classroom](https://classroom.google.com/share?url=https%3A%2F%2Fwww.mathcelebrity.com%2Fwidget%2Fgoogle-classroom)** or **[try it first](https://www.mathcelebrity.com/widget/google-classroom)**

## Add MathCelebrity to your class

1. Open the [MathCelebrity Calculator](https://www.mathcelebrity.com/widget/google-classroom) and select **Share to Google Classroom**.
2. Sign in to Google if prompted. Choose your class and select **Create material** for a calculator that students can use again.
3. Name it **MathCelebrity Calculator**, choose a topic if you like, and post it.
4. Students open the link from Classwork and enter a math problem. They can view the solution steps without creating a MathCelebrity account.

If the share button is unavailable, select **Copy link**. In Classroom, open **Classwork > Create > Material**, add the link and post it.

To check that it works, open the link and solve `3x+7=22`. The answer is `x = 5`, with the steps shown.

The [teacher guide](docs/teacher-guide.md) also explains how to share one calculator or a practice quiz.

## What to expect

- The link opens MathCelebrity. The calculator does not appear inside Google Classroom.
- Grades, rosters and assignments do not sync.
- The calculator shows full solutions, so do not count on it for tests or graded work where students should not see answers.

## Add a share link to your own page

This link works without any script. Google describes its form in the [Classroom share button guide](https://developers.google.com/workspace/classroom/guides/sharebutton):

```html
<a href="https://classroom.google.com/share?url=https%3A%2F%2Fwww.mathcelebrity.com%2Fwidget%2Fgoogle-classroom"
   target="_blank" rel="noopener noreferrer">Share to Google Classroom</a>
```

Always write the full address you want to share, and encode it. A complete page is in [examples/share-link.html](examples/share-link.html). Google's guide also describes a button that is drawn by a Google script.

To put the solver on your own website, use the [MathCelebrity widget](https://github.com/mathcelebrity/widget).

## Privacy

Problems that students solve are sent to MathCelebrity, which records the problem with the time, device information and IP address. See the [privacy policy](https://www.mathcelebrity.com/privacy.php).

The page for classes has no ads and no Google Analytics, and it loads no Google script. We keep one number a month for each of these: calculator opened, problem solved, link copied, share link selected, error. The numbers contain no problems, names or addresses.

Sharing the link gives MathCelebrity no access to your Google Classroom, including class names, rosters and grades. Students should not type personal information into the problem box. Your school decides whether the calculator meets its own privacy requirements.

## More

- [Teacher guide](docs/teacher-guide.md)
- [How we test it](docs/testing.md)
- [Notes on a native add-on](docs/native-addon-roadmap.md)
- [Changelog](CHANGELOG.md)
- Questions: [contact MathCelebrity](https://www.mathcelebrity.com/contact.php)

## License

[MIT](LICENSE)

Google Classroom is a trademark of Google LLC. This project is not made or endorsed by Google.
