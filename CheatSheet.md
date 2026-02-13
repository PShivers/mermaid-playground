# Mermaid Practice Template

## Exercise 1: Create "Should I Go Outside?" flowchart

## Planning (do this first!):

## - Start: Check weather

## - Decision: Is it raining?

## - If yes: Stay inside → Read book → End

## - If no: Go outside → Take walk → End

## Your code here:

```mermaid
flowchart TD
    %% Start writing below this line
```

## Exercise 2: Create "Making a Sandwich" flowchart

## Plan it yourself! Think about:

## - What's the first step?

## - Are there any decisions? (white bread or wheat?)

## - What are the actions in order?

## - How does it end?

```mermaid
flowchart TD
    %% Your code here
```

## Syntax Cheat Sheet

### Node ID Rules

- Can be letters/numbers: A, Start, step1
- No spaces in IDs: use Start not Start Point
- Labels can have spaces: Start[Start Point]

### Common Pattern

NodeID[Label Text] --> NextNode[Next Label]

### Shapes Quick Reference

[Square]           - Rectangle
(Rounded)          - Rounded corners
([Stadium])        - Pill/stadium
{Diamond}          - Decision point
{{Hexagon}}        - Hexagon
>Flag]             - Flag

### Connection Types:

-->               - Solid arrow
-->|text|         - Arrow with label
-.->              - Dotted arrow
==>               - Thick arrow
---               - Line (no arrow)

### Common Mistakes to Avoid:

❌ Start Point[Wake Up]        - Don't use spaces in node IDs
✅ StartPoint[Wake Up]          - Use camelCase or underscores

❌ flowchart                    - Missing direction
✅ flowchart TD                 - Always specify direction

❌ A -> B                       - Wrong arrow syntax
✅ A --> B                      - Use double dash

❌ {Decision} -->|yes| Next    - Can't put labels on decision nodes this way
✅ Decision{Is it ready?} -->|yes| Next[Do it]  - Put question inside {}