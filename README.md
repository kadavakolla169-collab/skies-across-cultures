# Skies Across Cultures

## Project Overview
This project visualizes and compares astronomical traditions across 40 global sky cultures. Different civilizations around the world look at the same stars but connect them into completely different shapes, names, and stories. This project makes these differences and similarities visible through interactive visualizations.

## Team
- Bhavya Sri Kadavakolla (Team Leader)
- Sahana Madhugiri Shankar
- Aryan Ashish Kathale
- Ayush Kapileshwar

**Indiana University, Bloomington — E538/E438 Information Visualization**

**Project Sponsor:** Doina Bucur, University of Twente

## Dataset
- **Primary:** constellation-lines dataset by Doina Bucur — https://github.com/doinab/constellation-lines
- **Secondary (future):** Stellarium Sky Cultures — https://github.com/Stellarium/stellarium-skycultures

## Repository Contents
- `skies_across_cultures.ipynb` — Main analysis and visualization notebook
- `cultures.csv` — Culture-level statistics (name, region, tradition type, constellation count)
- `shared_stars.csv` — Pairwise shared star counts between cultures
- `star_sharing.csv` — Star-level cross-cultural presence counts

## How to Run
1. Open Google Colab at https://colab.research.google.com
2. Upload the notebook `skies_across_cultures.ipynb`
3. Upload the three CSV files to the Colab runtime
4. Run all cells in order
5. Interactive visualizations will appear inline and be saved as HTML files

## Visualizations
1. **Fig. 2 — Constellations per Sky Culture** — Horizontal bar chart showing constellation counts color-coded by tradition type
2. **Fig. 3 — Culture Similarity Network** — Network graph showing pairwise cultural similarity based on shared stars
3. **Fig. 4 — Top Shared Stars** — Bar chart showing the 20 most widely shared stars across cultures

## Key Findings
- Literate traditions (Western and East Asian) have significantly more constellations than oral traditions
- Western and East Asian cultures share the most stars, forming a dense cluster
- The Big Dipper (Ursa Major) stars are the most universally recognized — delta UMa appears in 32 of 40 cultures
- 40 sky cultures show 3 distinct tradition clusters consistent with Bucur (2022)

## Tools Used
- Python (json, os, glob)
- NetworkX — network/graph analysis
- Plotly — interactive visualizations
- Pandas — data manipulation

## References
1. D. Bucur. The network signature of constellation line figures. PLOS ONE, 2022.
2. C. Kemp et al. Perceptual grouping explains similarities in constellations across cultures. Psychological Science, 2022.
