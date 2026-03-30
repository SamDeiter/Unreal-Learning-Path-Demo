# Unreal Learning Path - AI Augmentation Demo

This repository contains a prototype for an AI-powered pipeline designed to retrofit Unreal Engine 5 (UE5) instructional videos with pedagogical depth. It analyzes procedural "how-to" content and suggests conceptual augmentations to improve learning transfer and retention.

## Project Overview

Instructional videos for complex software like UE5 are often heavily procedural (showing *how* to do something) but lack conceptual framing (explaining *why* it works). This project identifies those gaps and provides a dashboard to visualize and interact with AI-generated augmentations.

### Key Components

-   **Main Application (`index.html`)**: The core learning path builder interface.
-   **Augmentation Dashboard (`augmentation_index.html`)**: A comprehensive dashboard showing the "Conceptual Health" of the entire video library. It tracks:
    -   Procedural vs. Conceptual ratios.
    -   Theory breaks and "Why" annotations.
    -   Missing prerequisites.
    -   Pedagogical grading (A-F) based on 11 evaluation criteria.
-   **Augmented Viewer (`augmentation_viewer.html`)**: An interactive video player that overlays AI-generated theory breaks, think prompts, and architectural warnings directly onto the content.
-   **Evaluation Viewer (`augmentation_evaluator.html`)**: A deep-dive view into the AI analysis of a specific video, showing the scoring matrix and suggested insertions.

## Data Structure

-   `augmentation_data/`: Contains individual JSON files for analyzed videos, organized by course code. These files include timestamps for suggested augmentations, quiz questions, and scores.
-   `data/`: Supplemental metadata including YouTube curation lists and search indexes.
-   `assets/`: Compiled CSS and JavaScript artifacts.

## Deployment & Development

This repository contains static build artifacts intended for hosting on GitHub Pages or any static site provider.

### Portability
Base paths in `index.html` have been converted to relative paths (`./`) to ensure the application works out-of-the-box when forked or renamed. The `404.html` file includes dynamic logic to handle Single Page Application (SPA) routing on GitHub Pages.

### Local Development
To run the project locally, you can use any static server. A `package.json` is provided for convenience:

```bash
npm install
npm start
```

### Missing Source
The original source code for the main application and the Python processing scripts (previously located in `scripts/`) are not present in this root directory.

## License
Refer to the original creators for licensing information regarding the Unreal Engine content and data.
