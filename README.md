
<div align="center">

# MISSING

### An Interactive Fictional Investigation Platform

**Uncover the truth. One clue at a time.**

React.js · JavaScript · React Flow · Fuse.js · Vite

</div>

---

## Overview

MISSING is an interactive web application that immerses users in fictional criminal investigations through evidence exploration, witness analysis, case discovery, and interactive investigation boards.

Designed and developed from concept to implementation, MISSING combines investigative storytelling, user-centered design, and modern front-end development to create an engaging digital experience.

Users can explore fictional cases, examine evidence, establish connections between clues, develop theories, and track their investigative progress.

## Key Features

### Case Discovery

- Search and explore fictional investigations.
- Filter cases by investigation category.
- Utilize fuzzy search for flexible search results.
- Access dynamic, case-specific investigation details.

### Interactive Investigation Board

- Drag and organize evidence within an interactive workspace.
- Establish visual connections between clues.
- Utilize zoom and navigation controls.
- Save evidence positions and connections automatically.
- Submit theories and receive case-specific feedback.

### Evidence Locker

- Explore case-specific evidence.
- Filter evidence by category.
- View photographs, documents, belongings, and other evidence.
- Access detailed evidence information through interactive modals.

### Witness Profiles

- Explore dynamically generated witness profiles.
- Review witness statements, credibility, and investigator notes.
- Retrieve profile information through an external REST API.

### Investigator Profile

- Save and manage investigations.
- Review investigation history.
- Track solved cases, achievements, and investigator progression.
- Update personal profile preferences.

### Responsive User Experience

- Responsive layouts across multiple screen sizes.
- Custom CSS styling and reusable components.
- Consistent typography, spacing, and visual hierarchy.
- Reduced-motion styling.
- Lazy-loaded pages for improved application performance.

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| React.js | Component-based application development |
| JavaScript | Application logic and interactivity |
| CSS3 | Custom styling and responsive layouts |
| React Router | Client-side navigation and dynamic routing |
| React Flow | Interactive investigation boards |
| Fuse.js | Fuzzy search functionality |
| Random User API | Dynamic witness profile generation |
| Local Storage | Client-side data persistence |
| Vite | Development environment and production builds |
| ESLint | Code quality and consistency |
| Figma | UX/UI design and interactive prototyping |
| Git & GitHub | Version control and project management |

## Application Architecture

MISSING utilizes a component-based, client-side architecture designed around reusable components, dynamic routing, case-specific data, and persistent application state.

The application consists of seven primary views:

| Page | Functionality |
| :--- | :--- |
| Home | Featured investigations and application introduction |
| Cases | Searchable and filterable investigation listings |
| Case Details | Case information and interactive witness profiles |
| Investigation Board | Visual evidence organization and theory submission |
| Evidence Locker | Evidence exploration and detailed evidence modals |
| Profile | Investigator progress and saved investigations |
| About | Application information and interactive FAQs |

## API Integration

MISSING integrates the [Random User API](https://randomuser.me/) to retrieve dynamically generated witness profile information.

Case-specific API seeds provide consistent witness identities for individual investigations. Loading and error states are implemented to handle asynchronous API responses.

## Data Persistence

The application utilizes browser Local Storage to retain investigation progress without requiring a backend database.

Persisted data includes:

- Saved investigations
- Evidence node positions
- Connections between evidence
- Submitted theories and evaluations
- Investigation history
- Completed investigations
- Profile preferences

Case-specific storage keys allow users to maintain separate progress across individual investigations.

## UX/UI Design

MISSING was designed in Figma before being developed into a functional React application.

The design emphasizes an immersive investigative atmosphere through a dark color palette, light blue accents, visual storytelling, and consistent interface patterns.

Custom CSS was implemented using Flexbox, CSS Grid, CSS variables, media queries, and transitions to maintain design consistency and responsive functionality.

[Explore the Figma Prototype](https://www.figma.com/proto/R3vacqAw9Xepyn4dJrxbKD/Dawson_Shaina_Milestone1?node-id=2016-2884&p=f&t=sFKk4hvaNJxp6mtK-0&scaling=scale-down&content-scaling=fixed&page-id=2001%3A22)

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/DawsonShaina-FS/missing-investigation-platform.git
```

Navigate to the project directory:

```bash
cd missing-investigation-platform
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL provided in your terminal.

## Production Build

Generate an optimized production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Development Highlights

- Transformed an interactive Figma prototype into a functional React application.
- Implemented reusable components and dynamic case-specific routing.
- Integrated external libraries and a REST API.
- Developed an interactive evidence visualization system.
- Implemented persistent investigation state.
- Utilized lazy loading and code splitting.
- Developed custom responsive styling without a CSS framework.

## Project Documentation

[Development Milestones & Academic Documentation](docs/academic-milestones.md)

## Future Enhancements

- User authentication and account management
- Backend API and database integration
- Cross-device investigation synchronization
- Expanded fictional investigation library
- Enhanced theory evaluation system
- Additional investigator achievements
- Improved accessibility and application performance

## Author

**Shaina Dawson**

Web Developer | UX/UI Designer | Digital Creative

[GitHub](https://github.com/DawsonShaina-FS) · [Email](mailto:dawsonshainalm@gmail.com)

## Disclaimer

MISSING is a fictional investigation platform created for interactive entertainment and educational purposes. The investigations are fictional and are not intended to represent actual criminal cases.

---

<div align="center">

**MISSING**

Uncover the truth. One clue at a time.

Designed & Developed by Shaina Dawson

</div>
