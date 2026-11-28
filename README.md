# Elham Moafa - Personal Portfolio

Portfolio Assignment 4 - Personal Web Application

**Student:** Elham Moafa  
**Student ID:** 202355270  
**Assignment 4 repository name:** `202355270-ElhamMoafa-assignment4`

## Project Description

This personal portfolio brings together my profile, projects, and skills. It builds on my earlier portfolio assignments with interactive project controls, live GitHub repository data, and saved visitor preferences. The website uses HTML, CSS, and JavaScript.

## Live Website

[Open the current portfolio](https://elhammoafa.github.io/202355270-ElhamMoafa-assignment4/)

The website is publicly hosted with GitHub Pages.

## Main Features

- Responsive layout and mobile navigation.
- Project filtering, text search, newest/oldest/title sorting, and an empty state with a reset button.
- GitHub API integration that displays up to six recent public repositories for an entered username.
- Loading, validation, empty-result, and request-error feedback.
- Light and dark themes saved in localStorage.
- Saved visitor name and a simulated sign-in state.
- A timer showing time spent on the current page.
- Contact form validation with helpful feedback.
- Keyboard focus styles, a skip link, and reduced-motion support.

## Run Locally

1. Download the repository ZIP and extract it, or clone the repository.
2. Open the project folder in Visual Studio Code.
3. If needed, install the Live Server extension by Ritwick Dey.
4. Right-click `index.html` and select **Open with Live Server**.
5. The website opens in your browser. Keep the folder structure unchanged so the stylesheet, script, and image load correctly.

No npm packages, build step, API key, or backend are required. Internet access is needed for GitHub data and Google Fonts. If the font cannot load, the browser uses a fallback font.

## User Guide

### Explore Projects

Select a project category, type a search term, and choose a sort order. These controls work together. If there are no matching projects, select **Show all projects** to reset the controls.

### Load GitHub Repositories

Go to **Live from GitHub**, enter a username such as `elhammoafa`, and select **Load repositories**. Select a repository name to open its GitHub page. Only public repository data is requested. If the request fails or GitHub limits requests, read the message and try again later.

### Change Visitor Preferences

Use the theme button to switch between light and dark modes. Enter a name and select **Save name** to personalize the greeting. The simulated sign-in button changes a local demonstration state. These settings are saved in the current browser when storage is available. The visit timer restarts when the page reloads.

### Check a Contact Message

Enter a name of at least two characters, a valid email address, and a message of at least ten characters. Select **Validate Message** to check the fields. The form does not send an email or save the message to a server.

## Project Structure

```text
index.html
css/
  styles.css
js/
  script.js
assets/
  images/
    elham-profile.png
docs/
  ai-usage-report.md
  technical-documentation.md
presentation/
  slides.pdf
  demo-video.mp4
README.md
.gitignore
```

The presentation folder is intended to contain the slides and the final recorded video for Assignment 4.

## Testing

I tested the final website in my browser. I checked project filtering, searching, sorting, the empty state, and reset. I also checked the mobile menu, contact form validation, the visit timer, and the layout on different screen sizes.

I refreshed the page to confirm that the theme, visitor name, and simulated sign-in state were saved. I tested GitHub repository loading and error messages, confirmed that my public repositories appeared, and opened a repository link to check that it led to the correct page. The features worked as expected during my tests.

## AI Use

I used ChatGPT and ChatGPT Work / Codex for code suggestions, explanations, debugging, code review, testing support, documentation, and presentation preparation. I reviewed and modified the suggestions and tested the final website. Detailed use cases, changes, verification, and the declaration are recorded in [the AI usage report](docs/ai-usage-report.md).

Complete conversations and original AI outputs belong in the separate `202355270-ElhamMoafa-assignment4-ai-evidence.zip`, submitted through Blackboard. The evidence ZIP and conversation logs are kept outside this repository. AI-assisted code commits should include an `Assisted-by` credit identifying the tool and the model when known.

## Technical Documentation

See [technical-documentation.md](docs/technical-documentation.md) for the implementation, API behavior, state management, accessibility choices, and test details.

## Current Limitations and Future Improvements

- Sign-in is a local simulation; real authentication is not implemented.
- The contact form validates fields but does not deliver messages.
- GitHub's public API can limit requests.
- Repository date formatting can be improved for consistent display across browser locales.
- Future work could include richer project case studies and real contact delivery.

