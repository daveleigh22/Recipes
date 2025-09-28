# Enhanced Dependency Analysis Visualization Recipe

This recipe provides everything you need to implement enhanced dependency visualization. The visualization combines multiple metrics to create powerful insights about your codebase architecture.

## What You'll Get

After following this recipe, you'll have:

- **Node size scaling** based on file size (lines of code or bytes)
- **Background color coding** based on git churn (commit frequency)
- **Border color highlighting** for high complexity files
- **Text styling** for recently changed files
- **Automatic legend generation** for easy interpretation
- **Git hook integration** for automated updates on commit
- **Manual commands** for on-demand generation


## Prerequisites

- Node.js (v14 or higher)
- Git repository
- Graphviz installed (`dot` command available)
- dependency-cruiser already set up in your project

### Installing Graphviz

**Windows:**
```bash
# Using Chocolatey
choco install graphviz

# Using Winget
winget install Graphviz.Graphviz
```

**macOS:**
```bash
# Using Homebrew
brew install graphviz
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt-get install graphviz

# RHEL/CentOS/Fedora
sudo yum install graphviz
```

## Step 1: Install Required Dependencies

Add dependency-cruiser to your project if not already installed:

```bash
npm install --save-dev dependency-cruiser
```

## Step 2: Create Configuration File

Create `scripts/scale-dot.config.js`:

```javascript
/**
 * Configuration for scale-dot.js
 *
 * This file contains all the configurable parameters for the dependency graph scaling.
 * Modify these values to adjust how the scaling works.
 */

module.exports = {
  // Method to determine file size: "loc" (lines of code) or "bytes" (file size)
  SIZE_METHOD: "loc",

  // Font size range: [minimum, maximum] in points
  FONTSIZE_RANGE: [10, 28],

  // Node width range: [minimum, maximum] in inches (Graphviz unit)
  WIDTH_RANGE: [0.8, 2.6],

  // Path prefix to strip from node IDs (if any)
  // e.g., "packages/app/" if your DOT ids have that prefix
  PATH_PREFIX_TO_STRIP: "",

  // Whether to enable debug logging
  DEBUG: false,

  // Git churn analysis settings
  ENABLE_CHURN: true,  // Enable git churn analysis for background colors
  CHURN_LOOKBACK: "6.months",  // Git log --since parameter (e.g., "3.months", "1.year")

  // Complexity analysis settings
  ENABLE_COMPLEXITY: true,  // Enable complexity analysis for border colors
  COMPLEXITY_THRESHOLD: 15,  // Cyclomatic complexity threshold for red borders

  // Custom scaling function (optional)
  // If provided, this function will be used instead of linear scaling
  // Function signature: (value, minVal, maxVal, [outMin, outMax]) => number
  // Example for logarithmic scaling:
  // CUSTOM_SCALE: (value, minVal, maxVal, [outMin, outMax]) => {
  //   if (minVal === maxVal) return (outMin + outMax) / 2;
  //   const logValue = Math.log(value + 1);
  //   const logMin = Math.log(minVal + 1);
  //   const logMax = Math.log(maxVal + 1);
  //   const t = (logValue - logMin) / (logMax - logMin);
  //   return outMin + t * (outMax - outMin);
  // }
  CUSTOM_SCALE: null,

  // Font settings
  FONT_FAMILY: "Verdana"  // Modern font family for the visualization (Windows-friendly sans-serif)
};
```

## Step 3: Create the Main Enhancement Script

Create `scripts/scale-dot.js`:

```javascript
#!/usr/bin/env node
/**
 * Enhanced scale-dot.js
 *
 * - Node size: file size (LOC)
 * - Background color: git churn (# commits touching the file in last N months)
 * - Border color: red if complexity (cyclomatic) > threshold
 *
 * Usage:
 *   node scripts/scale-dot.js reports/dependencies.dot
 *
 * It overwrites the input .dot file in-place. Commit before running if you
 * want an easy rollback.
 */

const fs = require("fs");
const path = require("path");
const { execSync } = require("child_process");

// Load configuration
const config = require("./scale-dot.config.js");

// ====== Configuration knobs ======
const PROJECT_ROOT = process.cwd(); // change if your .dot uses different base
const SIZE_METHOD = config.SIZE_METHOD;
const FONTSIZE_RANGE = config.FONTSIZE_RANGE;
const WIDTH_RANGE = config.WIDTH_RANGE;
const PATH_PREFIX_TO_STRIP = config.PATH_PREFIX_TO_STRIP;
const DEBUG = config.DEBUG;
const CUSTOM_SCALE = config.CUSTOM_SCALE;
const CHURN_LOOKBACK = config.CHURN_LOOKBACK || "6.months";  // git log --since
const COMPLEXITY_THRESHOLD = config.COMPLEXITY_THRESHOLD || 15;    // cyclomatic complexity
const ENABLE_CHURN = config.ENABLE_CHURN !== false;  // default to true
const ENABLE_COMPLEXITY = config.ENABLE_COMPLEXITY !== false;  // default to true
const FONT_FAMILY = config.FONT_FAMILY || "Verdana";  // default to Verdana
// =================================

const input = process.argv[2];
if (!input) {
  console.error("Usage: node scripts/scale-dot.js <path/to/graph.dot>");
  process.exit(1);
}

function readText(p) {
  try {
    return fs.readFileSync(p, "utf8");
  } catch (e) {
    return null;
  }
}

function countLOC(text) {
  if (!text) return 0;
  // crude but fast LOC: count non-empty lines
  return text
    .split(/\r?\n/g)
    .filter((l) => l.trim().length > 0)
    .length;
}

function fileStatScore(absPath) {
  try {
    if (!fs.existsSync(absPath)) return 0;
    if (SIZE_METHOD === "bytes") {
      const { size } = fs.statSync(absPath);
      return size;
    }
    // default: LOC
    const content = fs.readFileSync(absPath, "utf8");
    return countLOC(content);
  } catch {
    return 0;
  }
}

function getGitChurn(absPath) {
  if (!ENABLE_CHURN) return 0;
  try {
    const relPath = path.relative(PROJECT_ROOT, absPath).replace(/\\/g, "/");
    const output = execSync(
      `git log --since=${CHURN_LOOKBACK} --pretty=oneline -- "${relPath}"`,
      { encoding: "utf8", stdio: ['pipe', 'pipe', 'ignore'] }
    );
    return output.split("\n").filter(Boolean).length;
  } catch {
    return 0;
  }
}

function getComplexity(absPath) {
  if (!ENABLE_COMPLEXITY) return 0;
  try {
    // Simple complexity estimation based on control flow keywords
    const content = fs.readFileSync(absPath, "utf8");
    const complexityKeywords = [
      /\bif\b/g,
      /\belse\b/g,
      /\bfor\b/g,
      /\bwhile\b/g,
      /\bdo\b/g,
      /\bswitch\b/g,
      /\bcase\b/g,
      /\bcatch\b/g,
      /\bthrow\b/g,
      /\breturn\b/g,
      /\b&&\b/g,
      /\b\|\|\b/g,
      /\?\s*\w+\s*:/g, // ternary operators
    ];

    let complexity = 1; // base complexity
    complexityKeywords.forEach(keyword => {
      const matches = content.match(keyword);
      if (matches) {
        complexity += matches.length;
      }
    });

    return complexity;
  } catch {
    return 0;
  }
}

function wasChangedLastCommit(absPath) {
  try {
    const relPath = path.relative(PROJECT_ROOT, absPath).replace(/\\/g, "/");
    const output = execSync(`git diff --name-only HEAD~1 HEAD -- "${relPath}"`, { encoding: "utf8" });
    return output.split("\n").filter(Boolean).length > 0;
  } catch {
    return false;
  }
}

/**
 * Parse node ids from a DOT file.
 * Works for dependency-cruiser's DOT where nodes are quoted paths like:
 *   "src/foo.ts" [label=<...>];
 * We collect every quoted id that looks like a file path with an extension.
 */
function extractNodeIds(dot) {
  const ids = new Set();

  // Look for node definitions: "src/..." [label=<...> ...]
  // This matches the dependency-cruiser format
  const re = /"([^"]+)"\s*\[[^\]]*\]/g;
  let m;
  while ((m = re.exec(dot))) {
    const id = m[1];
    // Skip if it's an edge (contains ->)
    if (id.includes("->")) continue;
    // Only keep files with extensions
    if (/\.[a-zA-Z0-9]+$/.test(id)) {
      ids.add(id);
    }
  }

  if (DEBUG) {
    console.log(`Found ${ids.size} nodes to scale`);
  }
  return Array.from(ids);
}

function normalizeToFs(id) {
  // dependency-cruiser emits forward slashes; convert for OS
  let p = id;
  if (PATH_PREFIX_TO_STRIP && p.startsWith(PATH_PREFIX_TO_STRIP)) {
    p = p.slice(PATH_PREFIX_TO_STRIP.length);
  }
  // Make it relative to project root unless it already looks absolute
  if (path.isAbsolute(p)) return p;
  return path.join(PROJECT_ROOT, p.split("/").join(path.sep));
}

function scale(value, minVal, maxVal, [outMin, outMax]) {
  if (CUSTOM_SCALE) {
    return CUSTOM_SCALE(value, minVal, maxVal, [outMin, outMax]);
  }
  if (minVal === maxVal) return (outMin + outMax) / 2;
  const t = (value - minVal) / (maxVal - minVal);
  return outMin + t * (outMax - outMin);
}

function colorForChurn(value, minVal, maxVal) {
  if (minVal === maxVal) return "#e0f2fe"; // default light blue
  const t = (value - minVal) / (maxVal - minVal);

  // New color scheme: blue -> yellow -> green
  // Low churn: blue (#e0f2fe)
  // Medium churn: yellow (#fef3c7)
  // High churn: green (#dcfce7)

  let r, g, b;
  if (t < 0.5) {
    // Blue to Yellow (0% to 50%)
    const localT = t * 2; // 0 to 1
    r = Math.round(224 + (254 - 224) * localT);
    g = Math.round(242 + (243 - 242) * localT);
    b = Math.round(254 + (199 - 254) * localT);
  } else {
    // Yellow to Green (50% to 100%)
    const localT = (t - 0.5) * 2; // 0 to 1
    r = Math.round(254 + (220 - 254) * localT);
    g = Math.round(243 + (252 - 243) * localT);
    b = Math.round(199 + (231 - 199) * localT);
  }

  return `#${r.toString(16).padStart(2,"0")}${g.toString(16).padStart(2,"0")}${b.toString(16).padStart(2,"0")}`;
}

function buildAttrStatements(nodeData, minSize, maxSize, minChurn, maxChurn) {
  // We emit extra node statements that override size attrs, e.g.:
  // "src/foo.ts" [fontsize=24, width=2.0, fillcolor="#ff0000", color="red"];
  const statements = [];
  for (const [id, data] of nodeData.entries()) {
    const fontsize = Math.round(
      scale(data.size, minSize, maxSize, FONTSIZE_RANGE)
    );
    const width = scale(data.size, minSize, maxSize, WIDTH_RANGE).toFixed(2);
    const fillcolor = ENABLE_CHURN ? colorForChurn(data.churn, minChurn, maxChurn) : "#e0f2fe";
    const border = ENABLE_COMPLEXITY && data.complexity > COMPLEXITY_THRESHOLD ? "red" : "#94a3b8";
    const fontcolor = data.changedLastCommit ? "#006400" : "black";
    const style = data.changedLastCommit ? "filled,rounded,bold" : "filled,rounded";

    statements.push(
      `  "${id}" [fontsize=${fontsize}, width=${width}, style="${style}", fillcolor="${fillcolor}", color="${border}", fontname="${FONT_FAMILY}", shape="box", fontcolor="${fontcolor}"];`
    );
  }
  return statements.join("\n");
}

function insertAfterGraphOpen(dotText, insertText) {
  // Find the first '{' that opens the digraph {...}
  const idx = dotText.indexOf("{");
  if (idx === -1) return dotText + "\n" + insertText + "\n";
  const head = dotText.slice(0, idx + 1);
  const tail = dotText.slice(idx + 1);
  return `${head}\n${insertText}\n${tail}`;
}

function updateFontSettings(dotText) {
  // Replace Helvetica fonts with modern font from config
  let updatedText = dotText;

  // Replace graph-level font settings
  updatedText = updatedText.replace(/fontname="Helvetica-bold"/g, `fontname="${FONT_FAMILY}"`);
  updatedText = updatedText.replace(/fontname="Helvetica"/g, `fontname="${FONT_FAMILY}"`);
  updatedText = updatedText.replace(/fontname="Times-Roman"/g, `fontname="${FONT_FAMILY}"`);
  updatedText = updatedText.replace(/fontname="Times"/g, `fontname="${FONT_FAMILY}"`);

  // Add explicit font family setting at the graph level if not present
  if (!updatedText.includes(`fontname="${FONT_FAMILY}"`)) {
    // Find the digraph line and add fontname
    updatedText = updatedText.replace(
      /(strict digraph "[^"]*")\s*\{/,
      `$1 {\n  fontname="${FONT_FAMILY}";`
    );
  }

  // Ensure all nodes are rounded rectangles (not ovals/ellipses)
  updatedText = updatedText.replace(
    /node \[([^\]]*)\]/g,
    (match, attrs) => {
      // Make sure shape="box" is present for rounded rectangles
      if (!attrs.includes('shape=')) {
        return `node [${attrs}, shape="box"]`;
      } else {
        // Replace any shape that's not "box" with "box"
        return match.replace(/shape="[^"]*"/, 'shape="box"');
      }
    }
  );

  // Force font on all node and edge definitions
  updatedText = updatedText.replace(
    /node \[([^\]]*)\]/g,
    (match, attrs) => {
      if (!attrs.includes('fontname=')) {
        return `node [${attrs}, fontname="${FONT_FAMILY}"]`;
      }
      return match;
    }
  );

  updatedText = updatedText.replace(
    /edge \[([^\]]*)\]/g,
    (match, attrs) => {
      if (!attrs.includes('fontname=')) {
        return `edge [${attrs}, fontname="${FONT_FAMILY}"]`;
      }
      return match;
    }
  );

  // Remove dependency cruiser's fillcolor assignments from subgraph definitions only
  // This preserves our node-level churn colors while removing dependency cruiser's colors
  // Skip lines that are part of our enhanced attributes block
  const lines = updatedText.split('\n');
  let inEnhancedBlock = false;

  for (let i = 0; i < lines.length; i++) {
    const line = lines[i];

    // Check if we're entering our enhanced attributes block
    if (line.includes('// === auto-scaled by scale-dot.js ===')) {
      inEnhancedBlock = true;
      continue;
    }

    // Check if we're leaving the enhanced block (empty line or graph settings)
    if (inEnhancedBlock && (line.trim() === '' || line.includes('rankdir='))) {
      inEnhancedBlock = false;
    }

    // Only remove fillcolor if we're NOT in our enhanced block
    if (!inEnhancedBlock && line.includes('fillcolor=')) {
      lines[i] = line.replace(/fillcolor="[^"]*"/g, '');
      // Clean up any double commas that might have been created
      lines[i] = lines[i].replace(/,\s*,/g, ',');
      lines[i] = lines[i].replace(/,\s*\]/g, ']');
    }
  }

  updatedText = lines.join('\n');

  // Ensure white background for the graph AFTER removing dependency cruiser's colors
  if (updatedText.includes('style="rounded,bold,filled"') && !updatedText.includes('fillcolor="#ffffff"')) {
    updatedText = updatedText.replace(
      /style="rounded,bold,filled"(\s*)compound="true"/,
      'style="rounded,bold,filled" fillcolor="#ffffff"$1compound="true"'
    );
  }

  return updatedText;
}

// ---- main ----
const dotText = readText(input);
if (!dotText) {
  console.error(`Could not read ${input}`);
  process.exit(1);
}

const nodeIds = extractNodeIds(dotText);
if (nodeIds.length === 0) {
  console.warn("No node ids found; nothing to scale.");
  process.exit(0);
}

// Build comprehensive node data
const nodeData = new Map();
for (const id of nodeIds) {
  const absPath = normalizeToFs(id);
  const size = fileStatScore(absPath);
  const churn = getGitChurn(absPath);
  const complexity = getComplexity(absPath);
  const changedLastCommit = wasChangedLastCommit(absPath);

  nodeData.set(id, { size, churn, complexity, changedLastCommit });
}

const sizes = Array.from(nodeData.values()).map(d => d.size).filter((n) => n > 0);
const churns = Array.from(nodeData.values()).map(d => d.churn).filter((n) => n > 0);
const complexities = Array.from(nodeData.values()).map(d => d.complexity).filter((n) => n > 0);

if (sizes.length === 0) {
  console.warn("All scores are zero; skipping scaling.");
  process.exit(0);
}

const minSize = Math.min(...sizes);
const maxSize = Math.max(...sizes);
const minChurn = churns.length > 0 ? Math.min(...churns) : 0;
const maxChurn = churns.length > 0 ? Math.max(...churns) : 0;

// First add our enhanced attributes at the beginning
const attrBlock = buildAttrStatements(nodeData, minSize, maxSize, minChurn, maxChurn);
let newDot = insertAfterGraphOpen(dotText, `  // === auto-scaled by scale-dot.js ===\n${attrBlock}`);

// Then update font settings (this removes dependency cruiser's colors but preserves our enhanced attributes)
newDot = updateFontSettings(newDot);

fs.writeFileSync(input, newDot, "utf8");
if (!DEBUG) {
  console.log(
    `Enhanced ${nodeIds.length} nodes (size: ${minSize}-${maxSize}, churn: ${minChurn}-${maxChurn}, complexity: ${complexities.length > 0 ? Math.max(...complexities) : 0}) in ${input}`
  );
}
```

## Step 4: Create the Legend Generator

Create `scripts/generate-legend.js`:

```javascript
#!/usr/bin/env node
/**
 * generate-legend.js
 *
 * Generates a legend for the enhanced dependency visualization
 * showing what the colors and sizes mean.
 *
 * Usage:
 *   node scripts/generate-legend.js
 */

const fs = require("fs");
const path = require("path");

// Load configuration
const config = require("./scale-dot.config.js");

function generateLegendDot() {
  const legendDot = `digraph "Dependency Graph Legend" {
  rankdir="TB";
  node [shape="box", style="filled,rounded", fontname="${config.FONT_FAMILY || 'Verdana'}", fontsize="12"];
  edge [style="invis"];

  // Title
  title [label="Dependency Graph Legend", shape="none", fontsize="16", fontweight="bold"];

  // Size legend
  size_title [label="Node Size = File Size (Lines of Code)", shape="none", fontsize="14", fontweight="bold"];
  small_node [label="Small File\n(10-50 LOC)", width="0.8", fontsize="10", fillcolor="#e0f2fe", color="#94a3b8"];
  medium_node [label="Medium File\n(50-150 LOC)", width="1.7", fontsize="19", fillcolor="#e0f2fe", color="#94a3b8"];
  large_node [label="Large File\n(150+ LOC)", width="2.6", fontsize="28", fillcolor="#e0f2fe", color="#94a3b8"];

  // Churn legend
  churn_title [label="Background Color = Git Churn Gradient (Last ${config.CHURN_LOOKBACK})", shape="none", fontsize="14", fontweight="bold"];
  low_churn [label="Low Churn\n(Stable)", width="1.5", fontsize="14", fillcolor="#e0f2fe", color="#94a3b8"];
  medium_churn [label="Medium Churn\n(Moderate)", width="1.5", fontsize="14", fillcolor="#fef3c7", color="#94a3b8"];
  high_churn [label="High Churn\n(Active)", width="1.5", fontsize="14", fillcolor="#dcfce7", color="#94a3b8"];
  gradient_note [label="Note: Colors are interpolated between these values", shape="none", fontsize="10", fontstyle="italic"];

  // Complexity legend
  complexity_title [label="Border Color = Code Complexity", shape="none", fontsize="14", fontweight="bold"];
  normal_complexity [label="Normal Complexity\n(< ${config.COMPLEXITY_THRESHOLD})", width="1.5", fontsize="14", fillcolor="#e0f2fe", color="#94a3b8"];
  high_complexity [label="High Complexity\n(e ${config.COMPLEXITY_THRESHOLD})", width="1.5", fontsize="14", fillcolor="#e0f2fe", color="red"];

  // Last commit legend
  last_commit_title [label="Text Style = Changed in Last Commit", shape="none", fontsize="14", fontweight="bold"];
  not_changed [label="Not Changed\n(Normal Text)", width="1.5", fontsize="14", fillcolor="#e0f2fe", color="#94a3b8", style="filled,rounded", fontcolor="black"];
  changed_last_commit [label="Changed in Last Commit\n(Bold & Dark Green Text)", width="1.5", fontsize="14", fillcolor="#e0f2fe", color="#94a3b8", style="filled,rounded,bold", fontcolor="#006400"];

  // Layout
  title -> size_title [style="invis"];
  size_title -> small_node [style="invis"];
  small_node -> medium_node [style="invis"];
  medium_node -> large_node [style="invis"];
  large_node -> churn_title [style="invis"];
  churn_title -> low_churn [style="invis"];
  low_churn -> medium_churn [style="invis"];
  medium_churn -> high_churn [style="invis"];
  high_churn -> gradient_note [style="invis"];
  gradient_note -> complexity_title [style="invis"];
  complexity_title -> normal_complexity [style="invis"];
  normal_complexity -> high_complexity [style="invis"];
  high_complexity -> last_commit_title [style="invis"];
  last_commit_title -> not_changed [style="invis"];
  not_changed -> changed_last_commit [style="invis"];

  // Group size legend
  { rank="same"; small_node; medium_node; large_node; }

  // Group churn legend
  { rank="same"; low_churn; medium_churn; high_churn; }

  // Group complexity legend
  { rank="same"; normal_complexity; high_complexity; }

  // Group last commit legend
  { rank="same"; not_changed; changed_last_commit; }
}`;

  return legendDot;
}

function main() {
  const legendDot = generateLegendDot();
  const outputPath = path.join(process.cwd(), "reports", "dependency-legend.dot");

  // Ensure reports directory exists
  const reportsDir = path.dirname(outputPath);
  if (!fs.existsSync(reportsDir)) {
    fs.mkdirSync(reportsDir, { recursive: true });
  }

  // Write legend DOT file
  fs.writeFileSync(outputPath, legendDot, "utf8");
  console.log(`Legend DOT file generated: ${outputPath}`);

  // Generate PNG if dot is available
  try {
    const { execSync } = require("child_process");
    const pngPath = outputPath.replace(".dot", ".png");
    execSync(`dot -Tpng "${outputPath}" -o "${pngPath}"`, { stdio: 'pipe' });
    console.log(`Legend PNG generated: ${pngPath}`);
  } catch (error) {
    console.log("Note: PNG generation skipped (Graphviz dot command not available)");
    console.log("You can manually generate PNG with: dot -Tpng reports/dependency-legend.dot -o reports/dependency-legend.png");
  }
}

if (require.main === module) {
  main();
}

module.exports = { generateLegendDot };
```

## Step 5: Create Image Rotation Script (Optional)

If you want to maintain history of dependency graphs, create `scripts/rotate-dependency-images.js`:

```javascript
#!/usr/bin/env node

const fs = require('fs');
const path = require('path');

/**
 * Rotates dependency graph images for documentation
 * - Moves current latest to previous
 * - Prepares for new latest to be generated
 */

const docsImageDir = path.join(__dirname, '..', 'docs', 'static', 'img'); // Adjust path as needed
const latestImagePath = path.join(docsImageDir, 'dep_latest.png');
const previousImagePath = path.join(docsImageDir, 'dep_previous.png');

try {
  // Ensure the docs/static/img directory exists
  if (!fs.existsSync(docsImageDir)) {
    fs.mkdirSync(docsImageDir, { recursive: true });
    console.log('Created docs/static/img directory');
  }

  // Check if current latest exists
  if (fs.existsSync(latestImagePath)) {
    // Remove previous if it exists
    if (fs.existsSync(previousImagePath)) {
      fs.unlinkSync(previousImagePath);
      console.log('Removed old previous dependency graph');
    }

    // Move latest to previous
    fs.renameSync(latestImagePath, previousImagePath);
    console.log('Moved latest dependency graph to previous');
  } else {
    console.log('No existing latest dependency graph found - first time setup');
  }

  console.log('Dependency graph rotation completed successfully');
} catch (error) {
  console.error('Error rotating dependency graphs:', error.message);
  process.exit(1);
}
```

## Step 6: Configure dependency-cruiser

Create or update `.dependency-cruiser.cjs`:

```javascript
/** @type {import('dependency-cruiser').IConfiguration} */
module.exports = {
  forbidden: [
    // Prevent circular dependencies
    {
      name: 'no-circular',
      severity: 'error',
      comment: 'Circular dependencies create tight coupling and should be avoided',
      from: {},
      to: {
        circular: true
      }
    },
    // Add your own architectural rules here
    // Example: prevent components from importing API routes
    {
      name: 'no-components-to-api',
      severity: 'error',
      comment: 'Components should not directly import API routes',
      from: { path: '^src/components' },
      to: { path: '^src/api' }
    }
  ],
  options: {
    includeOnly: '^src/',
    exclude: {
      path: 'node_modules|__tests__|test-utils|\\.test\\.|\\.spec\\.'
    },
    tsConfig: {
      fileName: 'tsconfig.json'
    },
    reporterOptions: {
      dot: {
        collapsePattern: 'node_modules/[^/]+',
        theme: {
          graph: {
            splines: 'ortho'
          },
          modules: [
            {
              criteria: { path: '^src/api' },
              attributes: { fillcolor: '#ff6b6b', style: 'filled' }
            },
            {
              criteria: { path: '^src/components' },
              attributes: { fillcolor: '#45b7d1', style: 'filled' }
            },
            {
              criteria: { path: '^src/lib' },
              attributes: { fillcolor: '#6c5ce7', style: 'filled' }
            },
            {
              criteria: { path: '^src/types' },
              attributes: { fillcolor: '#a29bfe', style: 'filled' }
            }
          ]
        }
      }
    }
  }
};
```

## Step 7: Add NPM Scripts

Add these scripts to your `package.json`:

```json
{
  "scripts": {
    "deps:check": "depcruise src --config .dependency-cruiser.cjs --output-type err",
    "deps:visual:generate": "depcruise src --config .dependency-cruiser.cjs --output-type dot > reports/dependencies.dot",
    "deps:visual:scale": "node scripts/scale-dot.js reports/dependencies.dot",
    "deps:visual:render": "dot -Tpng reports/dependencies.dot -o reports/dependency-graph-full.png",
    "deps:visual:legend": "node scripts/generate-legend.js",
    "deps:visual": "npm run deps:visual:generate && npm run deps:visual:scale && npm run deps:visual:render && npm run deps:visual:legend",
    "deps:visual:publish": "npm run deps:visual:rotate && npm run deps:visual && npm run deps:visual:copy-latest",
    "deps:visual:rotate": "node scripts/rotate-dependency-images.js",
    "deps:visual:copy-latest": "cp reports/dependency-graph-full.png docs/static/img/dep_latest.png",
    "deps:report": "depcruise src --config .dependency-cruiser.cjs --output-type html > reports/dependency-report.html"
  }
}
```

**Note:** Adjust the copy commands for your platform:
- **Windows:** Use `copy` instead of `cp`
- **macOS/Linux:** Use `cp` as shown above

## Step 8: Manual Usage Commands

### Generate Enhanced Visualization

```bash
# Complete workflow (recommended)
npm run deps:visual

# Step by step
npm run deps:visual:generate   # Generate DOT file
npm run deps:visual:scale      # Apply enhancements
npm run deps:visual:render     # Generate PNG
npm run deps:visual:legend     # Generate legend
```

### Check Dependencies

```bash
# Check for violations
npm run deps:check

# Generate HTML report
npm run deps:report
```

### Generate Just the Legend

```bash
npm run deps:visual:legend
```

## Step 9: Set Up Git Hooks (Optional)

For automatic generation on commit, install husky:

```bash
npm install --save-dev husky
npm run prepare
```

Create `.husky/pre-commit`:

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Generate and update dependency graph
npm run deps:visual:publish

# Add the updated dependency graph images to the commit (if they exist)
if [ -f "docs/static/img/dep_latest.png" ]; then
  git add docs/static/img/dep_latest.png
fi
if [ -f "docs/static/img/dep_previous.png" ]; then
  git add docs/static/img/dep_previous.png
fi

# Run your tests here if desired
# npm test
```

Make it executable:

```bash
chmod +x .husky/pre-commit
```

## Step 10: Directory Structure

Ensure your project has this structure:

```
your-project/
├── scripts/
│   ├── scale-dot.config.js
│   ├── scale-dot.js
│   ├── generate-legend.js
│   └── rotate-dependency-images.js (optional)
├── reports/                    # Auto-created
│   ├── dependencies.dot
│   ├── dependency-graph-full.png
│   ├── dependency-legend.dot
│   └── dependency-legend.png
├── docs/static/img/           # Adjust path as needed
│   ├── dep_latest.png
│   └── dep_previous.png
├── .dependency-cruiser.cjs
├── .husky/
│   └── pre-commit (optional)
└── package.json
```

## Configuration Options

### Size Scaling Methods

```javascript
// In scale-dot.config.js
SIZE_METHOD: "loc"    // Lines of code (default)
SIZE_METHOD: "bytes"  // File size in bytes
```

### Custom Scaling Functions

```javascript
// Logarithmic scaling for extreme size differences
CUSTOM_SCALE: (value, minVal, maxVal, [outMin, outMax]) => {
  if (minVal === maxVal) return (outMin + outMax) / 2;
  const logValue = Math.log(value + 1);
  const logMin = Math.log(minVal + 1);
  const logMax = Math.log(maxVal + 1);
  const t = (logValue - logMin) / (logMax - logMin);
  return outMin + t * (outMax - outMin);
}

// Square root scaling for moderate compression
CUSTOM_SCALE: (value, minVal, maxVal, [outMin, outMax]) => {
  if (minVal === maxVal) return (outMin + outMax) / 2;
  const sqrtValue = Math.sqrt(value);
  const sqrtMin = Math.sqrt(minVal);
  const sqrtMax = Math.sqrt(maxVal);
  const t = (sqrtValue - sqrtMin) / (sqrtMax - sqrtMin);
  return outMin + t * (outMax - outMin);
}
```

### Git Churn Time Periods

```javascript
CHURN_LOOKBACK: "3.months"   // Last 3 months
CHURN_LOOKBACK: "1.year"     // Last year
CHURN_LOOKBACK: "30.days"    # Last 30 days
CHURN_LOOKBACK: "6.months"   // Default
```

### Complexity Thresholds

```javascript
COMPLEXITY_THRESHOLD: 10     // Conservative (more red borders)
COMPLEXITY_THRESHOLD: 15     // Default
COMPLEXITY_THRESHOLD: 25     // Liberal (fewer red borders)
```

## Interpreting the Visualization

### Node Sizes
- **Small nodes:** 10-50 LOC - Simple, focused files
- **Medium nodes:** 50-150 LOC - Moderate complexity
- **Large nodes:** 150+ LOC - Complex files that may need refactoring

### Background Colors
- **Light blue (#e0f2fe):** Low churn, stable files
- **Yellow (#fef3c7):** Medium churn, moderately active
- **Light green (#dcfce7):** High churn, frequently modified files

### Border Colors
- **Gray (#94a3b8):** Normal complexity
- **Red:** High complexity (e threshold) - potential risk areas

### Text Styling
- **Normal black text:** File not changed in last commit
- **Bold dark green text:** File was changed in the last commit

## Troubleshooting

### Common Issues

**"No node ids found"**
- Check that your DOT file contains node definitions
- Verify dependency-cruiser is generating the expected output
- Ensure your `src/` directory structure matches the configuration

**Git churn not working**
- Verify you're in a git repository
- Check that files have git history in the specified time period
- Try a longer `CHURN_LOOKBACK` period

**Graphviz not found**
- Install Graphviz: `brew install graphviz` (macOS) or `apt install graphviz` (Linux)
- Ensure `dot` command is available in your PATH

**Legend not generating**
- Check that the reports directory is writable
- Ensure Graphviz is properly installed
- The DOT file will still be generated even if PNG generation fails

### Performance Optimization

For large codebases:
- Use `SIZE_METHOD: "bytes"` for faster processing
- Set `ENABLE_CHURN: false` if git analysis is slow
- Set `ENABLE_COMPLEXITY: false` if not needed
- Enable `DEBUG: true` to see processing details

## Advanced Usage

### Framework-Specific Rules

**Next.js App Router:**
```javascript
// Add to .dependency-cruiser.cjs forbidden rules
{
  name: 'no-api-routes-to-pages',
  severity: 'error',
  comment: 'API routes should not import page components',
  from: { path: '^src/app/api' },
  to: { path: '^src/app/(?!api)' }
}
```

**React Components:**
```javascript
{
  name: 'no-components-to-api',
  severity: 'error',
  comment: 'Components should not directly import API routes',
  from: { path: '^src/components' },
  to: { path: '^src/api' }
}
```

### Integration with CI/CD

```yaml
# GitHub Actions example
name: Dependency Analysis
on: [push, pull_request]

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run deps:check
      - run: npm run deps:visual
      - uses: actions/upload-artifact@v3
        with:
          name: dependency-graphs
          path: reports/*.png
```

## Summary

This recipe provides a complete, production-ready dependency analysis system that:

 **Scales node sizes** based on file complexity
 **Color-codes backgrounds** based on git activity
 **Highlights complexity** with border colors
 **Shows recent changes** with text styling
 **Generates legends** automatically
 **Integrates with git hooks** for automation
 **Provides manual commands** for on-demand use
 **Supports customization** through configuration

The enhanced visualization makes it easy to identify:
- **Refactoring candidates** (large, high-churn files)
- **Risk areas** (high complexity with red borders)
- **Active development areas** (recent changes with bold text)
- **Stable components** (small, blue background, normal borders)

Copy these scripts to your project, adjust the configuration for your needs, and enjoy powerful architectural insights!
