# Technical Documentation

## 1. Project Overview

The Assignment 4 portfolio is a static, client-side website built with HTML, CSS, and vanilla JavaScript. It presents the owner's profile, projects, skills, and contact form, and adds interactive project controls, public GitHub repository data, visitor preferences, and a visit timer.

The published portfolio is available at [the Assignment 4 website](https://elhammoafa.github.io/202355270-ElhamMoafa-assignment4/).

## 2. File Structure

```text
index.html                  Page content and semantic structure
css/styles.css              Theme, layout, responsive styles, and motion
js/script.js                Interactive features and browser-side behavior
assets/images/              Profile image and other visual assets
docs/ai-usage-report.md     AI usage log and declaration
docs/technical-documentation.md
presentation/slides.pdf     Presentation slides
presentation/demo-video.mp4 Recorded demonstration
README.md                   Setup and user guide
.gitignore                  Git exclusions
```

The page loads `css/styles.css` and `js/script.js` from `index.html`; the script uses the `defer` attribute so it runs after the HTML has been parsed. The project does not require a package manager, build step, backend, or API key.

## 3. Main Page Sections

The HTML document uses semantic landmarks and sections for the header and navigation, introduction, About, Projects, GitHub repositories, Skills, visitor preferences, Contact, and footer. Navigation links point to section IDs on the same page. Project cards and form controls are present in the HTML; JavaScript updates their state and content in response to user input.

## 4. JavaScript Modules and Behavior

The script is organized into small initialization functions and starts them after their definitions: `initAppearance()`, `initProjects()`, `initGitHub()`, `initVisitor()`, `initContact()`, and `initReveal()`.

### Appearance and navigation

`initAppearance()` applies the saved color theme, updates the theme button label and icon, and controls the mobile navigation. The menu button updates `aria-expanded` and its accessible label. Selecting a mobile navigation link closes the menu and moves keyboard focus to the destination section. Pressing Escape while the menu is open closes it and returns focus to the menu button. The greeting changes according to the visitor's local time.

### Project discovery

Project cards include category and date data in HTML attributes. `initProjects()` stores each card's category, title, date, and searchable text. Category filters, text search, and sorting work together. Sorting supports newest first, oldest first, and title order; filtering and searching hide cards that do not match. The results message reports the visible count, and an empty state appears when nothing matches. The reset button restores the All Projects filter, clears the search, selects newest first, and returns focus to the search field.

### GitHub repositories

The visitor enters a username in the GitHub section. The code validates the username format and requests up to six public repositories, ordered by recently updated, from:

```text
https://api.github.com/users/{username}/repos?sort=updated&per_page=6&type=owner
```

The interface shows a loading message and then repository cards with a repository link, description, language, and last-updated date. Repository content is added with DOM elements and `textContent`. External links open in a new tab with `noopener noreferrer`.

The request uses an `AbortController` with a ten-second timeout; a new submission cancels an earlier request. The interface handles invalid usernames, missing accounts (404), rate limits (403 or 429), other HTTP errors, empty repository lists, unexpected responses, network failures, and timeouts with status messages.

### Visitor preferences and timer

A small storage wrapper catches browser storage errors so the site remains usable when `localStorage` is blocked. The theme, visitor name, and demonstration sign-in state use these keys:

| Key | Stored value |
|---|---|
| `portfolio-theme` | `light` or `dark` |
| `portfolio-visitor-name` | Visitor-entered name |
| `portfolio-demo-signed-in` | `true` or `false` |

The sign-in control only changes a local demonstration state; it does not authenticate a person or contact a server. The visit timer starts when the page loads, updates once per second while the page is visible. Display updates pause while the document is hidden; elapsed time is recalculated from the original start time when the page becomes visible again. It is not saved between page loads.

### Contact form

The contact form validates a trimmed name of at least two characters, a valid email address, and a trimmed message of at least ten characters. Invalid fields receive `aria-invalid`, a useful message is displayed, and focus moves to the field that needs attention. On valid input, the page confirms that the details passed validation and clears the form. It does not send an email or store contact details on a server.

### Reveal effects

`initReveal()` uses `IntersectionObserver` to reveal marked elements as they enter the viewport. If the browser does not support the observer, or the visitor prefers reduced motion, the content is shown without the reveal effect.

## 5. Styling and Responsive Layout

The stylesheet defines color variables for the light theme and overrides them when the document has `data-theme="dark"`. Layouts use CSS Grid and Flexbox. At widths up to 760 pixels, the navigation changes to a toggleable menu, multi-column sections stack into one column, repository cards become a single column, and project controls adapt to the available width. The stylesheet includes visible keyboard focus states and a `prefers-reduced-motion` media query.

The page uses Google Fonts when available and has fallback font families for when the external font stylesheet cannot load.

## 6. Privacy and External Services

- The only external data request in the described interactions is to GitHub's public API, using the username entered by the visitor.
- No GitHub token or private repository data is used.
- Theme, visitor name, and demonstration sign-in state remain in the current browser's local storage when available.
- Contact details are validated in the browser and are not submitted to a server.
- GitHub may rate-limit unauthenticated requests; the page displays a message and the visitor can retry later.

## 7. Running the Project Locally

1. Clone or download the repository and extract it.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` with the Live Server extension, or open the file directly in a browser.
4. Keep the folder structure intact so the CSS, JavaScript, and image paths resolve.

Internet access is needed for Google Fonts and live GitHub repository data. The other portfolio interactions run in the browser.

## 8. Verification Notes

I tested the website in my browser. I checked project filtering, search, sorting, the empty state and reset; mobile navigation; contact validation; the timer; responsive layouts; and saved theme, name, and demonstration sign-in state after refresh. I also tested GitHub repository loading and error messages and opened a repository link to confirm the correct page. The tested features worked as expected. I confirmed that the Assignment 4 deployment opened at the published link. These statements describe my own browser checks; no unrecorded benchmark score or additional-browser result is claimed.

For a final review, check the following in the deployed site:

- Try each project filter with and without a search term, change sort order, and use reset.
- Load a valid GitHub username, then try an invalid or unknown username and a network failure if available.
- Use the theme, visitor name, and demonstration sign-in controls, then refresh the page.
- Submit invalid and valid contact form values and confirm the form explains that it does not send email.
- Check navigation and layout at a narrow viewport and verify content remains visible with reduced motion enabled.
