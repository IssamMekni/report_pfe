# PFE Report - AI-Powered UML Diagram Generation Platform

This repository contains the LaTeX source files for a PFE (Projet de Fin d'Études / End-of-Studies Project) report documenting the development of an intelligent UML diagram generation platform.

## Project Overview

The project addresses the need for an intelligent platform that combines textual diagram precision with natural language accessibility, democratizing UML creation while maintaining professional standards.

### Key Features

- **AI-Powered Diagram Generation**: Uses natural language processing to interpret user requirements and automatically generate UML diagrams
- **PlantUML Integration**: Leverages PlantUML for comprehensive UML support and high-quality output
- **Collaborative Features**: Enables team-based development with version control
- **Community Marketplace**: Facilitates template sharing and knowledge exchange

### Technologies Used

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Authentication**: NextAuth
- **Diagram Rendering**: PlantUML
- **Object Storage**: MinIO

## Report Structure

The report follows an academic structure covering:

1. **Overview** - Project context, problem statement, and proposed solution
2. **Project Setup** - Analysis, specifications, and Scrum methodology
3. **Sprint I** - Infrastructure Setup
4. **Sprint II** - Authentication & Landing Page
5. **Sprint III** - Projects Management
6. **Sprint IV** - Diagram Management & Workspace
7. **Sprint V** - Community Interaction & Profiles
8. **Sprint VI** - Administration
9. **Conclusion** - Summary and future perspectives

## Building the Report

### Prerequisites

- LaTeX distribution (TeX Live, MiKTeX, etc.)
- Required packages: inputenc, fontenc, lmodern, microtype, graphicx, amsmath, amssymb, hyperref, fancyhdr, sectsty, tocloft, setspace, indentfirst, minitoc, csvsimple, longtable, array, float, multirow, tabularx, listings, xcolor, pdfpages, geometry

### Compilation

```bash
pdflatex report.tex
pdflatex report.tex
pdflatex report.tex  # Run three times for proper TOC and minitoc generation
```

## Repository Structure

```
├── report.tex          # Main LaTeX file
├── chapters/           # Chapter files
├── pictures/           # Images and diagrams
├── diagrams/           # PlantUML diagrams
├── screenshots/        # Application screenshots
├── cover-page_GLSI.pdf # Cover page
└── backlog.csv         # Product backlog data
```

## Author

This project was developed as part of an end-of-studies project (PFE) in Software Engineering (GLSI).

## License

This is an academic project. All rights reserved.
