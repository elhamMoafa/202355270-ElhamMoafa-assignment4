# Technical Documentation - Portfolio Assignment 4

**Student:** Elham Moafa  
**Student ID:** 202355270  
**Updated:** 2026-11-28

## Website and Repository

- [Live website](https://elhammoafa.github.io/202355270-ElhamMoafa-assignment4/)
- [Public repository](https://github.com/elhamMoafa/202355270-ElhamMoafa-assignment4)

The website builds on the portfolio from the earlier assignments. It is a static front-end application deployed with GitHub Pages. It does not require a backend, npm installation, build process, or API key.

## Structure

- `index.html` contains the page sections, navigation, project cards, form fields, and status messages.
- `css/styles.css` defines colors, responsive layouts, themes, keyboard focus styles, and reduced-motion rules.
- `js/script.js` manages project controls, GitHub requests, visitor preferences, the timer, and contact validation.
- `assets/images/elham-profile.png` contains the profile illustration.
- `docs/ai-usage-report.md` records AI assistance and the usage declaration.
- `presentation/slides.pdf` contains the presentation slides. The recorded presentation is added as `presentation/demo-video.mp4` when ready.

## Project Discovery

The project cards are already present in the HTML. Each card has a category, searchable text, and an ISO date. JavaScript reads this information when the feature starts. `updateProjects()` combines the selected category and search query, sorts cards by date or title, and updates their visibility and the result count. If there are no results, an empty state appears. The reset button restores all categories, an empty search, and newest-first sorting.

## GitHub API Integration

The visitor enters a GitHub username. After validating the format, the page requests up to six recent public repositories from:

```text
https://api.github.com/users/{username}/repos?sort=updated&per_page=6&type=owner
```

`{username}` is replaced with the visitor's input. Repository cards show the name, description or fallback text, language, and update date. Repository names link to GitHub and open in a separate tab with `noopener noreferrer`.

The implementation handles invalid input, loading, empty results, an unknown account, rate limits, HTTP errors, network failure, and a ten-second timeout. A new lookup cancels the previous request and prevents an older response from replacing newer results. Repository text is inserted using text nodes. The application uses no access token and requests no private repository data.

## State and Privacy

The theme, visitor name, and simulated sign-in state are stored in `localStorage`. Storage access is wrapped in error handling so blocked storage does not stop the page from working. Settings belong to the current browser and are not shared between devices.

Simulated sign-in changes only the interface state; it is not real authentication. The visit timer measures time since the page loaded and restarts on reload. Updates pause while the tab is hidden, and the elapsed time is recalculated when the tab becomes visible.

## Contact Validation

The form requires a trimmed name of at least two characters, a valid email address, and a message of at least ten characters. Invalid fields receive feedback and focus. Valid details produce a confirmation and clear the form. This demonstration does not send an email or store the message on a server.

## Accessibility and Performance

Controls have labels and visible keyboard focus. Status messages use live regions. Project filter buttons expose their pressed state, and the navigation toggle exposes its expanded state. Selecting a mobile navigation link closes the menu. Escape also closes it and returns focus to the toggle. A skip link supports keyboard navigation.

Responsive layouts adapt the page for narrow screens. Reduced-motion preferences are respected. The profile image has explicit dimensions to reserve space. Google Fonts has fallback fonts. The application uses plain HTML, CSS, and JavaScript, without a front-end framework. Avoiding repeated card parsing and cancelling outdated requests reduce unnecessary work.

## Verification Performed

I tested the final website in my browser. I checked:

- Local files, the profile image, and navigation links.
- Project filtering, searching, date sorting, the empty state, and reset.
- Theme, visitor name, and simulated sign-in state after refreshing the page.
- Opening and closing the mobile menu.
- GitHub repository loading and error feedback.
- Opening a displayed repository and confirming the correct GitHub page.
- Contact validation with invalid and valid details.
- The visit timer and the layout on different screen sizes.

The tested features worked as expected. I confirmed that the Assignment 4 deployment opened at the live link above. These checks describe my own browser testing. No Lighthouse score or cross-browser result is stated here.

## Current Limitations and Future Work

The contact form and sign-in remain demonstrations. Future work could include message delivery, real authentication, richer project case studies, and consistent repository date formatting across browser locales. Testing in additional browsers and on physical devices can extend the current checks.
