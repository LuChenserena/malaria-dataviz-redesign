# Data Visualization Critique & Dashboard Architecture: Global Malaria Elimination 🌍📊

This repository contains an academic critique of a published World Health Organization (WHO) infographic and a comprehensive UX/UI redesign proposal for a mobile-optimized interactive dashboard[cite: 6, 7]. 

The project demonstrates advanced applications of **Visual Encoding Theory**, focusing on spatial de-biasing, handling extreme data ranges, and structuring drill-down narratives for global health policymakers[cite: 6, 7].

## 📋 Project Objective
To evaluate an author-driven, static infographic for analytical effectiveness and reconstruct it into a reader-driven interactive dashboard that accurately portrays the timeline of 99 countries achieving malaria-free certification (1960s–2010s)[cite: 6, 7].

## 🔍 Part 1: The Critique (Visual Encoding Flaws)
A rigorous evaluation of the original infographic revealed several critical flaws that hindered analytical utility[cite: 6]:
* **Distorted Temporal Scales:** The original designer compressed the spatial distance for the 1990s into a narrow gap to skip over a historical lull in international eradication efforts, completely losing precise chronological order[cite: 6].
* **Misleading Magnitude Channels (2D Bubbles):** Relying entirely on 2D circular areas to encode populations resulted in severe discriminability issues, rendering smaller countries as unreadable "microscopic bubbles"[cite: 6].
* **Expressiveness Principle Violation:** The chart incorrectly applied a diverging colormap (purple-to-pink) to represent a simple sequential timeline, confusing the viewer without a clarifying legend[cite: 6].

## 🛠 Part 2: The Redesign (Solutions & Information Architecture)
To resolve these issues and support fair cross-country comparisons, a mobile-optimized interactive dashboard was architected with the following data product strategies[cite: 7]:

### 1. Spatial De-biasing via Hex-Tile Map
* Traditional maps allow highly populated or large-landmass countries to dominate the display. The redesign implemented a **Hex-Tile Map**, assigning exactly equal visual weight to all 99 certified malaria-free countries[cite: 7]. 
* A derived categorical variable (`Continent`) was encoded using hue, allowing users to pre-attentively identify regional patterns[cite: 7].

### 2. Logarithmic Scaling for Extreme Ranges
* To resolve the extreme population gaps between nations (e.g., the United States vs. Mauritius), the inaccurate 2D bubble encodings were replaced with a position-based scatterplot[cite: 7].
* By applying a **Logarithmic Scale** to the y-axis, countries with drastically different population sizes can be compared accurately on a common aligned scale[cite: 7].

### 3. Linked Highlighting & Drill-Down Narrative
* Designed three main entry points (Map, Bar Chart, Scatterplot) coordinated through **linked highlighting**[cite: 7]. 
* Interactive continent filters allow policymakers to drill down from a global macroeconomic overview to specific regional trends, while interactive tooltips preserve precise country-level data (e.g., population rank, exact certification year) without cluttering the mobile screen[cite: 7].
* Mathematical accuracy was restored to the timeline axes, using proximity and a salient red star annotation to highlight the critical 1990s funding stagnation[cite: 7].

## 📂 Repository Structure
```text
├── README.md
├── visual_encoding_critique.pdf      # Detailed analysis of the original infographic's flaws
└── dashboard_redesign_prototype.pdf  # The proposed interactive mobile dashboard architecture
