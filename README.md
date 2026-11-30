# Personal Portfolio Website

A responsive personal portfolio website for Sofonias Mekonnen, a full-stack developer based in Addis Ababa, Ethiopia. The project presents his profile, skills, projects, and contact information in a single-page experience.

## Features

- Responsive fixed navigation with a mobile menu
- Hero section with a profile photograph and primary call-to-action links
- About section with experience and education details
- "Fun Facts" section
- Skill cards rendered from JavaScript data
- Project cards loaded from a local `projects.json` file
- Project category filters
- Project details modal
- Loading, error, retry, and empty-project states
- Contact form with client-side validation
- Desktop, tablet, and mobile layouts

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- JSON
- Unsplash and third-party image-hosted assets

No framework, package manager, build step, or external JavaScript library is required.

## Project Structure

```text
.
|-- index.html        # Page structure and content
|-- style.css         # Layout, component styles, and responsive rules
|-- script.js         # Navigation, skills, project loading, filters, modal, and form logic
|-- projects.json     # Project data used by the project section
|-- DSC_8537.JPG      # Local portrait image
|-- README.md         # Project documentation
`-- PRD.md            # Product requirements and acceptance criteria
```

## Getting Started

### Run locally

Use a local HTTP server rather than opening `index.html` through `file://`, because `script.js` uses `fetch()` to load `projects.json`.

From the project directory with Python:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Alternatively, serve the directory with VS Code Live Server or another static-server extension.

## Customization

### Personal information

Update the text and contact details directly in `index.html`.

The local profile image is configured in `index.html` as:

```html
./DSC_8537.JPG
```

Replace that file or update the `src` value to use another image.

### Skills

Edit the `skillsData` array in `script.js`. Each skill uses:

```json
{
  "id": 1,
  "name": "HTML",
  "category": "Frontend",
  "level": "Advanced",
  "language": "html5",
  "image": "https://example.com/skill-image.jpg"
}
```

### Projects

Edit `projects.json` to add, remove, or update projects. Each project should use this shape:

```json
{
  "userId": 1,
  "id": 1,
  "title": "E-Commerce Website",
  "body": "A modern e-commerce platform.",
  "category": "JavaScript",
  "image": "https://example.com/project-image.jpg",
  "technologies": ["HTML", "CSS", "JavaScript"]
}
```

Supported project filters are `All`, `JavaScript`, `HTML/CSS`, and `Other`.

## Important Limitations

- The contact form currently performs only local client-side validation and does not send email or store submissions.
- The contact form markup is not yet fully connected to the validation fields in `script.js`; the submission wiring needs to be completed before it can be considered functional.
- Project data is read only from `projects.json`; it is not connected to a remote API or database.
- Skill and project images hosted by third-party services require a network connection.
- The project can be deployed to any static web host, such as GitHub Pages, Netlify, or Vercel.

## Browser Support

The site uses standard HTML, CSS, and JavaScript features and is intended to work in modern desktop and mobile browsers.
