<html>
<body>
<!--StartFragment--><h1><span>AfroDidática</span></h1><p><em><span>Historical Research, Spatial Analysis, and Educational Applications</span></em></p><p><strong><span>AfroDidática</span></strong><span> is a digital project dedicated to the historical exploration and teaching of Ancient and Medieval Africa. It brings together geographical visualization, chronological analysis, structured historical records, documentary references, and AI-assisted educational tools within an interactive web application.</span></p><p><span>The project seeks to facilitate the examination of African societies within their own historical, political, and cultural contexts, while supporting comparative approaches that situate African developments within broader regional and global histories.</span></p><p><span>This Wiki serves as an entry point for researchers, historians, educators, and others interested in the project's resources, research methods, and technical development.</span></p><div><hr></div><h2><span>1. Research Objectives</span></h2><p><span>AfroDidática is organized around the relationship between historical evidence, spatial representation, and the interpretation of African history.</span></p><p><span>Its principal objectives are to:</span></p><ul><li><p><strong><span>Explore historical geography:</span></strong><span> examine the geographical distribution and chronological development of African political entities, cultural formations, and networks of interaction.</span></p></li><li><p><strong><span>Support comparative historical inquiry:</span></strong><span> investigate differences and connections between African societies and developments in other regions.</span></p></li><li><p><strong><span>Improve access to historical references:</span></strong><span> bring together selected documentary excerpts, historical descriptions, and bibliographic material within an accessible research interface.</span></p></li><li><p><strong><span>Encourage critical historical interpretation:</span></strong><span> distinguish historical evidence from geographical approximations, analytical models, and pedagogical representations.</span></p></li><li><p><strong><span>Connect research and education:</span></strong><span> support the development of teaching materials informed by historical context and available documentary information.</span></p></li></ul><p><span>The project places particular emphasis on the diversity and historical agency of African societies, avoiding approaches that reduce African history to a single region, political tradition, or period of external domination.</span></p><p><span>Its educational orientation also responds to the challenges of teaching African history in different curricular contexts, including those established in Brazil.</span></p><div><hr></div><h2><span>2. Exploring AfroDidática</span></h2><p><span>The application currently provides several interconnected modules for historical exploration and educational use.</span></p><h3><span>Interactive Historical Map</span></h3><p><span>The map enables users to explore African historical entities through geographical and chronological representations.</span></p><p><span>Users can navigate between a curated collection of historical records and a broader dataset derived from Polaris, select individual entities, and examine available contextual information.</span></p><p><span>The interface also incorporates cartographic overlays and temporal interactions. These visualizations should be understood as interpretive representations rather than definitive reconstructions of historical territorial boundaries.</span></p><h3><span>Parallel Historical Timeline</span></h3><p><span>The timeline situates selected African historical developments alongside events and processes in other regions, including Europe and Asia.</span></p><p><span>Its comparative organization provides a starting point for examining chronological relationships, differences in historical development, and the limitations of conventional periodization.</span></p><h3><span>Comparative Historical Analysis</span></h3><p><span>The comparison module allows users to examine historical entities alongside one another using available attributes such as political organization, population, language, and other recorded characteristics.</span></p><p><span>The depth of comparison depends on the information available for the selected records. Missing data should not be interpreted as historical absence.</span></p><h3><span>Historical Records and References</span></h3><p><span>Individual historical records may contain descriptions, chronological information, references to primary documents, bibliographic entries, and additional structured historical attributes.</span></p><p><span>These materials support further investigation but do not replace critical engagement with the original sources and scholarly literature.</span></p><h3><span>AI-Assisted Educational Resources</span></h3><p><span>AfroDidática includes tools for generating educational materials and historical quizzes using a generative AI service.</span></p><p><span>The system can incorporate selected historical information, documentary material, educational levels, and instructional preferences into requests for teaching resources.</span></p><p><span>Certain quiz content is also available through locally defined fallback material.</span></p><p><strong><span>AI-generated content must be reviewed for factual accuracy, source attribution, and pedagogical suitability before academic or classroom use.</span></strong><span> It should not be treated as independently verified historical scholarship.</span></p><div><hr></div><h2><span>3. Historical Data and Methodological Considerations</span></h2><p><span>AfroDidática combines different categories of historical information. Understanding their origins and limitations is essential for research-oriented use.</span></p><h3><span>Curated Historical Records</span></h3><p><span>The application contains a curated collection of African historical entities with structured geographical, chronological, descriptive, and documentary fields.</span></p><p><span>Some records include attributes identified in the codebase as Seshat data, alongside references to historical documents and academic publications.</span></p><p><span>The presence of these fields does not, by itself, establish a live connection to the Seshat Global History Databank or independent verification of every recorded value.</span></p><h3><span>Polaris-Derived Data</span></h3><p><span>The repository also contains datasets and processing scripts associated with Polaris.</span></p><p><span>These resources expand the historical entities available for exploration. Their transformations, selection criteria, geographical assignments, and correspondence with original source records require explicit documentation for reproducible scholarly use.</span></p><h3><span>Spatial and Chronological Interpretation</span></h3><p><span>Historical geospatial visualization involves methodological choices.</span></p><p><span>In particular:</span></p><ul><li><p><span>A geographical point does not necessarily describe the full territorial extent of a historical polity.</span></p></li><li><p><span>Modelled areas of influence are not equivalent to directly documented political boundaries.</span></p></li><li><p><span>Chronological ranges may simplify contested, gradual, or regionally uneven historical processes.</span></p></li><li><p><span>The absence of information in a structured dataset is not evidence that a historical phenomenon did not exist.</span></p></li></ul><p><span>Users conducting scholarly research should therefore distinguish between original evidence, transcribed or curated information, derived data, and visual interpretation.</span></p><p><span>The repository documents the current implementation. Complete source provenance and independent validation of every historical representation should not be assumed.</span></p><div><hr></div><h2><span>4. Getting Started</span></h2><p><span>AfroDidática can be explored by running the application locally or by examining its source code and historical datasets.</span></p><h3><span>Running the application</span></h3><p><span>The project uses React, TypeScript, Vite, and a Node.js/Express backend.</span></p><p><strong><span>Requirements:</span></strong><span> Node.js 22 and npm.</span></p><p><span>Clone the repository and install its dependencies:</span></p><pre><code><span>git clone https://github.com/joaohenrique7950/AfroDidatica-.git
cd AfroDidatica-
npm ci</span></code></pre><p><span>Start the development server:</span></p><pre><code><span>npm run dev</span></code></pre><p><span>Open </span><code><span>http://localhost:3000</span></code><span> in your browser.</span></p><p><span>AI-assisted generation requires a Gemini API key configured through the application's environment settings. The existing historical records and visualization modules can be explored without generating AI content.</span></p><p><span>For additional technical information, consult the </span><a href="https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md"><span>repository README</span></a><span>.</span></p><h3><span>Suggested exploration</span></h3><p><span>A useful initial exploration involves selecting an African historical entity from the curated dataset, examining its associated information, and locating it within the historical timeline.</span></p><p><span>Users can then compare the entity with another historical record, switch to the Polaris-derived dataset, and evaluate how the available information changes across different data representations.</span></p><p><span>Researchers are encouraged to consult the underlying records whenever a visualization raises questions about chronology, geography, or historical interpretation.</span></p><div><hr></div><h2><span>5. Wiki Contents</span></h2><p><span>This Wiki is intended to develop into a reference for the historical, methodological, and educational dimensions of AfroDidática.</span></p><p><span>The following subjects define its proposed organization. Dedicated pages will be added progressively.</span></p>
Area | Topics
-- | --
Historical Research | Historical datasets, documentary sources, historiographical references
Spatial and Temporal Analysis | Cartographic representations, geographical modelling, chronological comparison
Educational Applications | Pedagogical resources, historical quizzes, AI-assisted teaching
Technical Reference | Application setup, software components, data processing
Project Information | Research team, contributions, project development, attribution

<h3><span>Available resources</span></h3><ul><li><p><a href="https://github.com/joaohenrique7950/AfroDidatica-"><span>Source Code and Repository</span></a></p></li><li><p><a href="https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md"><span>Project README</span></a></p></li><li><p><a href="https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/defaultDataset.ts"><span>Curated Historical Dataset</span></a></p></li><li><p><a href="https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/polarisPoints.ts"><span>Polaris Historical Dataset</span></a></p></li><li><p><a href="https://github.com/joaohenrique7950/AfroDidatica-/commits/main/"><span>Repository History</span></a></p></li></ul><div><hr></div><h2><span>6. Project Status</span></h2><p><span>AfroDidática is maintained as a publicly accessible software repository containing implemented historical visualization, comparative analysis, educational generation, and testing components.</span></p><p><span>The present Wiki describes capabilities identifiable in the repository as of </span><strong><span>November 13, 2026</span></strong><span>. It does not imply that every historical dataset, cartographic model, or AI-generated result has undergone independent academic validation.</span></p><p><span>The project's implementation and available resources may change as development proceeds. The repository and its commit history provide the primary record of those changes.</span></p><div><hr></div><p><em><span>AfroDidática — Historical inquiry, digital methods, and education.</span></em></p><!--EndFragment-->
</body>
</html># AfroDidática

*Historical Research, Spatial Analysis, and Educational Applications*

**AfroDidática** is a digital project dedicated to the historical exploration and teaching of Ancient and Medieval Africa. It brings together geographical visualization, chronological analysis, structured historical records, documentary references, and AI-assisted educational tools within an interactive web application.

The project seeks to facilitate the examination of African societies within their own historical, political, and cultural contexts, while supporting comparative approaches that situate African developments within broader regional and global histories.

This Wiki serves as an entry point for researchers, historians, educators, and others interested in the project's resources, research methods, and technical development.

---

## 1. Research Objectives

AfroDidática is organized around the relationship between historical evidence, spatial representation, and the interpretation of African history.

Its principal objectives are to:

- **Explore historical geography:** examine the geographical distribution and chronological development of African political entities, cultural formations, and networks of interaction.
- **Support comparative historical inquiry:** investigate differences and connections between African societies and developments in other regions.
- **Improve access to historical references:** bring together selected documentary excerpts, historical descriptions, and bibliographic material within an accessible research interface.
- **Encourage critical historical interpretation:** distinguish historical evidence from geographical approximations, analytical models, and pedagogical representations.
- **Connect research and education:** support the development of teaching materials informed by historical context and available documentary information.

The project places particular emphasis on the diversity and historical agency of African societies, avoiding approaches that reduce African history to a single region, political tradition, or period of external domination.

Its educational orientation also responds to the challenges of teaching African history in different curricular contexts, including those established in Brazil.

---

## 2. Exploring AfroDidática

The application currently provides several interconnected modules for historical exploration and educational use.

### Interactive Historical Map

The map enables users to explore African historical entities through geographical and chronological representations.

Users can navigate between a curated collection of historical records and a broader dataset derived from Polaris, select individual entities, and examine available contextual information.

The interface also incorporates cartographic overlays and temporal interactions. These visualizations should be understood as interpretive representations rather than definitive reconstructions of historical territorial boundaries.

### Parallel Historical Timeline

The timeline situates selected African historical developments alongside events and processes in other regions, including Europe and Asia.

Its comparative organization provides a starting point for examining chronological relationships, differences in historical development, and the limitations of conventional periodization.

### Comparative Historical Analysis

The comparison module allows users to examine historical entities alongside one another using available attributes such as political organization, population, language, and other recorded characteristics.

The depth of comparison depends on the information available for the selected records. Missing data should not be interpreted as historical absence.

### Historical Records and References

Individual historical records may contain descriptions, chronological information, references to primary documents, bibliographic entries, and additional structured historical attributes.

These materials support further investigation but do not replace critical engagement with the original sources and scholarly literature.

### AI-Assisted Educational Resources

AfroDidática includes tools for generating educational materials and historical quizzes using a generative AI service.

The system can incorporate selected historical information, documentary material, educational levels, and instructional preferences into requests for teaching resources.

Certain quiz content is also available through locally defined fallback material.

**AI-generated content must be reviewed for factual accuracy, source attribution, and pedagogical suitability before academic or classroom use.** It should not be treated as independently verified historical scholarship.

---

## 3. Historical Data and Methodological Considerations

AfroDidática combines different categories of historical information. Understanding their origins and limitations is essential for research-oriented use.

### Curated Historical Records

The application contains a curated collection of African historical entities with structured geographical, chronological, descriptive, and documentary fields.

Some records include attributes identified in the codebase as Seshat data, alongside references to historical documents and academic publications.

The presence of these fields does not, by itself, establish a live connection to the Seshat Global History Databank or independent verification of every recorded value.

### Polaris-Derived Data

The repository also contains datasets and processing scripts associated with Polaris.

These resources expand the historical entities available for exploration. Their transformations, selection criteria, geographical assignments, and correspondence with original source records require explicit documentation for reproducible scholarly use.

### Spatial and Chronological Interpretation

Historical geospatial visualization involves methodological choices.

In particular:

- A geographical point does not necessarily describe the full territorial extent of a historical polity.
- Modelled areas of influence are not equivalent to directly documented political boundaries.
- Chronological ranges may simplify contested, gradual, or regionally uneven historical processes.
- The absence of information in a structured dataset is not evidence that a historical phenomenon did not exist.

Users conducting scholarly research should therefore distinguish between original evidence, transcribed or curated information, derived data, and visual interpretation.

The repository documents the current implementation. Complete source provenance and independent validation of every historical representation should not be assumed.

---

## 4. Getting Started

AfroDidática can be explored by running the application locally or by examining its source code and historical datasets.

### Running the application

The project uses React, TypeScript, Vite, and a Node.js/Express backend.

**Requirements:** Node.js 22 and npm.

Clone the repository and install its dependencies:

```bash
git clone https://github.com/joaohenrique7950/AfroDidatica-.git
cd AfroDidatica-
npm ci
```

Start the development server:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

AI-assisted generation requires a Gemini API key configured through the application's environment settings. The existing historical records and visualization modules can be explored without generating AI content.

For additional technical information, consult the [[repository README](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md)](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md).

### Suggested exploration

A useful initial exploration involves selecting an African historical entity from the curated dataset, examining its associated information, and locating it within the historical timeline.

Users can then compare the entity with another historical record, switch to the Polaris-derived dataset, and evaluate how the available information changes across different data representations.

Researchers are encouraged to consult the underlying records whenever a visualization raises questions about chronology, geography, or historical interpretation.

---

## 5. Wiki Contents

This Wiki is intended to develop into a reference for the historical, methodological, and educational dimensions of AfroDidática.

The following subjects define its proposed organization. Dedicated pages will be added progressively.

| Area | Topics |
|---|---|
| **Historical Research** | Historical datasets, documentary sources, historiographical references |
| **Spatial and Temporal Analysis** | Cartographic representations, geographical modelling, chronological comparison |
| **Educational Applications** | Pedagogical resources, historical quizzes, AI-assisted teaching |
| **Technical Reference** | Application setup, software components, data processing |
| **Project Information** | Research team, contributions, project development, attribution |

### Available resources

- [[Source Code and Repository](https://github.com/joaohenrique7950/AfroDidatica-)](https://github.com/joaohenrique7950/AfroDidatica-)
- [[Project README](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md)](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/README.md)
- [[Curated Historical Dataset](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/defaultDataset.ts)](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/defaultDataset.ts)
- [[Polaris Historical Dataset](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/polarisPoints.ts)](https://github.com/joaohenrique7950/AfroDidatica-/blob/main/src/data/polarisPoints.ts)
- [[Repository History](https://github.com/joaohenrique7950/AfroDidatica-/commits/main/)](https://github.com/joaohenrique7950/AfroDidatica-/commits/main/)

---

## 6. Project Status

AfroDidática is maintained as a publicly accessible software repository containing implemented historical visualization, comparative analysis, educational generation, and testing components.

The present Wiki describes capabilities identifiable in the repository as of **November 13, 2026**. It does not imply that every historical dataset, cartographic model, or AI-generated result has undergone independent academic validation.

The project's implementation and available resources may change as development proceeds. The repository and its commit history provide the primary record of those changes.

---

*AfroDidática - 2026.*