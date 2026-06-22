# How to use the Mermaid component

## Description

The `Mermaid` component is used to render diagrams and flowcharts from plain-text syntax using the Mermaid library.

## Usage

### 1. Standard Block syntax (Recommended)

You can write your Mermaid diagram syntax directly inside a block component wrapper.

```markdown
::mermaid
```mermaid
graph TD
  A["Start"] --> B{"Is it working?"}
  B -- Yes --> C["Great!"]
  B -- No --> D["Check config"]
```
::
```

### 2. Prop syntax

Alternatively, you can pass the diagram as a single-line or multi-line string using the `value` prop.

```markdown
::mermaid{value="graph TD\n  A --> B"}
::
```
