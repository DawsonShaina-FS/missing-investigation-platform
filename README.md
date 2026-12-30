
<div align="center">

# MISSING

### An Interactive Fictional Investigation Platform

**Uncover the truth. One clue at a time.**

**[Explore the Live Application](https://missing-investigation-platform.vercel.app)**

React.js · JavaScript · React Flow · Fuse.js · Vite

</div>

---

## Overview

MISSING is an interactive web application that immerses users in fictional criminal investigations through evidence exploration, witness analysis, case discovery, and interactive investigation boards.

Designed and developed from concept to implementation, MISSING combines investigative storytelling, user-centered design, and modern front-end development to create an engaging digital experience.

Users can explore fictional cases, examine evidence, establish connections between clues, develop theories, and track their investigative progress.

---

## Application Showcase

### Homepage

An immersive introduction to the world of fictional investigations, featuring curated cases and opportunities to begin an investigation.

![MISSING Homepage](docs/screenshots/home.png)

### Case Discovery & Case Details

Explore fictional investigations through flexible search, category filtering, and dynamic case-specific information.

| Case Discovery | Case Details |
| :---: | :---: |
| ![Case Discovery](docs/screenshots/cases.png) | ![Case Details](docs/screenshots/case-details.png) |

### Interactive Investigation Board

An interactive workspace that allows investigators to organize evidence, establish visual connections between clues, and develop investigative theories.

![Interactive Investigation Board](docs/screenshots/investigation-board.png)

### Evidence Locker & Investigator Profile

Explore case-specific evidence, manage saved investigations, and track investigative progress through a personalized dashboard.

| Evidence Locker | Investigator Profile |
| :---: | :---: |
| ![Evidence Locker](docs/screenshots/evidence-locker.png) | ![Investigator Profile](docs/screenshots/profile.png) |

### About MISSING

Discover the platform's purpose, investigative experience, and interactive features.

<p align="center">
  <img src="docs/screenshots/about.png" alt="About MISSING" width="85%">
</p>


---

## Key Features

### Case Discovery

- Explore a collection of fictional investigations.
- Filter cases by investigation category.
- Utilize fuzzy search for flexible and intuitive search results.
- Access dynamic, case-specific investigation details.
- Save investigations for future exploration.

### Interactive Investigation Board

- Drag and organize evidence within an interactive workspace.
- Establish visual connections between clues.
- Utilize zoom and navigation controls.
- Create, remove, and reset evidence connections.
- Automatically save evidence positions and connections.
- Submit investigative theories and receive case-specific feedback.

### Evidence Locker

- Explore case-specific evidence.
- Filter evidence by category.
- Review photographs, documents, belongings, and surveillance footage.
- Access detailed evidence information through interactive modals.

### Witness Profiles

- Explore dynamically generated witness profiles.
- Review witness statements, credibility, and investigator notes.
- Retrieve profile information through an external REST API.
- Maintain consistent witness identities across individual investigations.

### Investigator Profile

- Save and manage investigations.
- Review investigation history.
- Track solved cases and achievements.
- Monitor investigator progression.
- Update personal profile preferences.

### Responsive User Experience

- Responsive layouts across multiple screen sizes.
- Custom CSS styling and reusable components.
- Consistent typography, spacing, and visual hierarchy.
- Reduced-motion styling.
- Interactive feedback and navigation.
- Lazy-loaded pages for improved application performance.

---

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| React.js | Component-based application development |
| JavaScript | Application logic and interactivity |
| HTML5 | Semantic application structure |
| CSS3 | Custom styling and responsive layouts |
| React Router | Client-side navigation and dynamic routing |
| React Flow | Interactive investigation boards |
| Fuse.js | Fuzzy search functionality |
| Random User API | Dynamic witness profile generation |
| Fetch API | Asynchronous data retrieval |
| Local Storage | Client-side data persistence |
| Vite | Development environment and production builds |
| ESLint | Code quality and consistency |
| Figma | UX/UI design and interactive prototyping |
| Git & GitHub | Version control and project management |

---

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

### Reusable Components

The application incorporates reusable React components to maintain design consistency, minimize repetitive code, and support future scalability.

These components include:

- Navigation
- Buttons
- Cards
- Evidence modals

### Dynamic Routing

React Router enables seamless client-side navigation throughout the application.

Dynamic route parameters allow individual investigations to display their own case information, evidence, witness profiles, and investigation boards without requiring separate page components for every case.

---

## API Integration

MISSING integrates the [Random User API](https://randomuser.me/) to retrieve dynamically generated witness profile information.

The application utilizes the Fetch API and React's useEffect hook to retrieve and process asynchronous JSON data.

Case-specific API seeds provide consistent witness identities for individual investigations. Loading and error states are implemented to handle asynchronous API responses.

---

## External Libraries

### React Flow

[React Flow](https://reactflow.dev/) powers the interactive investigation board, allowing users to visually organize evidence and establish connections between clues.

Implementation includes:

- Draggable evidence nodes
- Interactive edge connections
- Zoom and navigation controls
- Custom evidence imagery
- Persistent node positions and connections
- Investigation board reset functionality

### Fuse.js

[Fuse.js](https://www.fusejs.io/) provides fuzzy search functionality, allowing users to discover investigations without requiring exact case titles or spelling.

This creates a more flexible and intuitive search experience throughout the application.

---

## Data Persistence

MISSING utilizes browser Local Storage to retain investigation progress without requiring a backend database.

Persisted data includes:

- Saved investigations
- Evidence node positions
- Connections between evidence
- Submitted theories and evaluations
- Investigation history
- Completed investigations
- Profile preferences

Case-specific storage keys allow users to maintain separate progress across individual investigations.

This approach supports persistent client-side functionality while maintaining a lightweight application architecture.

---

## UX/UI Design

MISSING was designed in Figma before being developed into a functional React application.

The design emphasizes an immersive investigative atmosphere through a dark color palette, light blue accents, visual storytelling, and consistent interface patterns.

The interface was developed using custom CSS rather than a prebuilt styling framework, allowing greater control over the visual identity and overall user experience.

### Design Principles

- User-centered design
- Visual hierarchy
- Consistent interface patterns
- Immersive storytelling
- Responsive layouts
- Intuitive navigation
- Accessibility considerations

### Styling Techniques

- CSS Grid
- Flexbox
- CSS custom properties
- Media queries
- Gradients
- Transitions
- Interactive hover states
- Reduced-motion styling

[Explore the Original Figma Prototype](https://www.figma.com/proto/R3vacqAw9Xepyn4dJrxbKD/Dawson_Shaina_Milestone1?node-id=2016-2884&p=f&t=sFKk4hvaNJxp6mtK-0&scaling=scale-down&content-scaling=fixed&page-id=2001%3A22)

---

## Performance & Optimization

The application incorporates several development practices to support performance, maintainability, and scalability.

- Lazy loading and route-based code splitting
- Reusable component architecture
- Case-specific data structures
- Organized page-level stylesheets
- Persistent client-side state
- Production build optimization through Vite
- Dependency security auditing
- ESLint code quality checks

---

## Getting Started

### Prerequisites

Ensure the following are installed on your system:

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

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL provided in your terminal.

---

## Production Build

Generate an optimized production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Run code quality checks:

```bash
npm run lint
```

Check dependencies for known security vulnerabilities:

```bash
npm audit
```

---

## Development Highlights

- Transformed an interactive Figma prototype into a functional React application.
- Developed seven primary application views.
- Implemented reusable components and dynamic case-specific routing.
- Integrated external libraries and a REST API.
- Developed an interactive evidence visualization system.
- Implemented persistent investigation state.
- Developed case-specific theory evaluation functionality.
- Utilized lazy loading and code splitting.
- Created custom responsive styling without a CSS framework.
- Utilized Git branching and version control throughout development.

---

## Project Documentation

MISSING was developed through an iterative design and development process, progressing from initial research and prototyping to functional implementation, styling, and optimization.

Additional documentation detailing the original project milestones, development challenges, technical decisions, and accomplishments is available below.

[Development Milestones & Academic Documentation](docs/academic-milestones.md)

---

## Future Enhancements

- User authentication and account management
- Backend API development
- Database integration
- Cross-device investigation synchronization
- Expanded fictional investigation library
- Enhanced theory evaluation system
- Additional investigator achievements
- Advanced evidence interaction
- Continued accessibility improvements
- Continued application performance optimization

---

## Author

### Shaina Dawson

**Web Developer | UX/UI Designer | Digital Creative**

Bridging technology, design, and creativity to build meaningful digital experiences.

[GitHub](https://github.com/DawsonShaina-FS) · [Email](mailto:dawsonshainalm@gmail.com)

---

## Disclaimer

MISSING is a fictional investigation platform created for interactive entertainment and educational purposes. The investigations, characters, and narratives are fictional and are not intended to represent actual criminal cases.

---

<div align="center">

# MISSING

**Uncover the truth. One clue at a time.**

Designed & Developed by Shaina Dawson

</div>
