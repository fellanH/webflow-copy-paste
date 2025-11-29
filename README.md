# Webflow Copy-Paste Tool

**Project Goal:** Speed up Webflow development by automating the conversion of Figma designs into Webflow-compatible components.

A tool that enables AI agents to convert Figma designs (via Figma MCP) directly into Webflow components that can be pasted into the Designer, with project-specific rules for consistent structure and styling.

## Intended Workflow

1. **AI Agent → Figma MCP**: Agent uses Figma MCP (Model Context Protocol) to access Figma designs
2. **Figma Buildmode**: Agent uses Figma Buildmode's "Implement this design" feature to extract design specifications
3. **Conversion**: Agent converts Figma design to Webflow JSON component using `figma-to-webflow.js` converter
4. **Paste to Webflow**: Generated JSON component can be pasted directly into Webflow Designer (Cmd/Ctrl + V)
5. **Project Rules**: `webflow-rules.json` provides project-specific settings for consistent Webflow structure, class naming, and component patterns

## The Problem It Solves

**Manual Webflow Development is Slow**: Converting Figma designs to Webflow requires:
- Manually recreating layouts and components
- Matching styles and spacing
- Ensuring consistent structure across components
- Time-consuming copy-paste and styling work

**Solution**: Automated conversion pipeline that:
- ✅ Extracts designs directly from Figma via MCP
- ✅ Converts to Webflow-compatible JSON format
- ✅ Applies project-specific rules for consistency
- ✅ Generates components ready to paste into Webflow Designer
- ✅ Maintains referential integrity with smart UUID regeneration

## Why Not Devlink?

**Devlink Limitations**: While Devlink offers one-way export and import capabilities, it has critical limitations that prevent the workflow we need:

- **🔒 Locked Components**: Imported components are locked and cannot be modified in Webflow Designer
- **🚫 One-Way Only**: Export doesn't allow LLM-assisted coding modifications and re-import as real Webflow elements
- **❌ No Iterative Workflow**: You can't export → modify with AI → re-import as editable Webflow elements
- **⚠️ Limited Flexibility**: The one-way nature prevents the iterative, AI-assisted development workflow we require

**This Project's Approach**: We generate native Webflow JSON that:
- ✅ Creates **real, editable Webflow elements** (not locked components)
- ✅ Allows **full Designer access** to modify and style components
- ✅ Enables **iterative AI-assisted development** (export → modify → paste → iterate)
- ✅ Supports **bidirectional workflow** with Figma designs and Webflow elements
- ✅ Maintains **complete control** over component structure and styling

**Why This Matters**: We're not satisfied with the current set of tools available. To keep Webflow viable as a development platform in an AI-assisted workflow, we need tools that allow:
- AI agents to generate and modify Webflow components
- Seamless iteration between design tools and Webflow
- Full Designer functionality without component locks
- Integration with modern LLM-assisted development workflows

This project aims to solve these limitations and provide the flexibility needed for modern Webflow development.

## How It Works

### Conversion Pipeline

1. **Figma MCP Integration**: AI agent accesses Figma designs through Model Context Protocol
2. **Design Extraction**: Uses Figma Buildmode "Implement this design" to get structured design data
3. **Rule-Based Conversion**: `figma-to-webflow.js` applies conversion rules from `webflow-rules.json`:
   - Maps Figma components to Webflow patterns
   - Applies project-specific class library
   - Enforces consistent structure (sections → containers → content)
   - Generates Webflow-compatible JSON
4. **UUID Regeneration**: Smart UUID mapping ensures referential integrity:
   ```javascript
   const idMap = new Map();
   const jsonString = comp.data.replace(
       /[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/g, 
       (match) => {
           if (!idMap.has(match)) {
               idMap.set(match, crypto.randomUUID());
           }
           return idMap.get(match);
       }
   );
   ```
5. **Direct Paste**: Generated JSON can be pasted directly into Webflow Designer

### Project-Specific Configuration

`webflow-rules.json` allows you to customize:
- **Class Library**: Pre-defined CSS classes (padding, containers, grids)
- **Component Patterns**: Standard structures for sections, cards, buttons
- **Figma Mappings**: How Figma components map to Webflow patterns
- **Conversion Rules**: Default structure, naming conventions, auto-wrapping behavior

Edit `webflow-rules.json` to match your Webflow project's design system and conventions.

## Project Structure

```
webflow-copy-paste/
├── index.html              # Component library dashboard (for manual component management)
├── figma-to-webflow.js     # Figma to Webflow converter class
├── webflow-rules.json      # Project-specific design system rules and patterns
├── components/
│   ├── index.json          # Component manifest
│   └── test-component.json # Example component
└── README.md
```

### Key Files

- **`figma-to-webflow.js`**: Core converter class that transforms Figma designs into Webflow JSON
- **`webflow-rules.json`**: Configuration file for project-specific settings:
  - Class library definitions
  - Component patterns
  - Figma-to-Webflow mappings
  - Conversion rules and defaults
- **`index.html`**: Browser-based dashboard for managing and copying components manually

## Webflow JSON Format

Webflow uses the `@webflow/XscpData` format:
```json
{
  "type": "@webflow/XscpData",
  "payload": {
    "nodes": [
      {
        "_id": "uuid",
        "type": "Block|Heading|Link|Paragraph",
        "tag": "div|h1|a|p",
        "classes": ["class-uuid-1"],
        "children": ["child-uuid-1"],
        "data": { ... }
      }
    ],
    "styles": [ ... ]
  }
}
```

## Configuration: webflow-rules.json

Customize `webflow-rules.json` for your project:

### Class Library
Define reusable CSS classes:
```json
"classLibrary": {
  "padding": {
    "global": { "name": "padding-global", ... },
    "section": {
      "large": { "name": "padding-section-large", ... }
    }
  },
  "containers": {
    "large": { "name": "container-large", ... }
  }
}
```

### Component Patterns
Define standard component structures:
```json
"componentPatterns": {
  "section": {
    "structure": [
      { "type": "Block", "classes": ["padding-global", "padding-section-large"], ... }
    ]
  }
}
```

### Figma Mappings
Map Figma components to Webflow patterns:
```json
"figmaMappings": {
  "componentName": {
    "Section": { "pattern": "section", "rules": { ... } }
  }
}
```

## CMS Collection Handling

When pasting components with CMS Collection Lists, Webflow has **Cross-Site Paste Protection**:

1. The tool removes `collectionId` to prevent conflicts
2. Paste the component into Webflow
3. Manually select the Collection in settings
4. Re-bind fields manually (Webflow drops orphaned bindings)

## Troubleshooting

- **Component not pasting**: Ensure JSON uses `application/json` MIME type
- **UUID errors**: Smart UUID regeneration should prevent this; ensure component JSON is complete
- **Structure inconsistencies**: Review and update `webflow-rules.json` to match your project patterns
- **Figma conversion issues**: Verify Figma MCP connection and design structure matches expected format

## Development Status

- ✅ Core converter framework (`figma-to-webflow.js`)
- ✅ Rules engine and pattern matching
- ✅ Class library system
- ✅ UUID regeneration for Webflow compatibility
- ⚠️ Figma MCP integration (requires AI agent implementation)
- ⚠️ Complete conversion methods (parseFigmaData, applyPattern, etc.)
