# Learning Mermaid - Step by Step

## Step 1: Start simple

flowchart TD
    Start --> End

## Step 2: Add meaningful labels

flowchart TD
    Start([Wake Up]) --> End([Start Day])

## Step 3: Add a decision

flowchart TD
    Start([Wake Up]) --> Coffee{Need Coffee?}
    Coffee --> End([Start Day])

## Step 4: Add branching paths

flowchart TD
    Start([Wake Up]) --> Coffee{Need Coffee?}
    Coffee -->|Yes| MakeCoffee[Make Coffee]
    Coffee -->|No| End([Start Day])

## Step 5: Break down the "Make Coffee" step

flowchart TD
    Start([Wake Up]) --> Coffee{Need Coffee?}
    Coffee -->|Yes| Beans[Get Coffee Beans]
    Coffee -->|No| End([Start Day])
    Beans --> Grind[Grind Beans]
    Grind --> Brew[Brew Coffee]

## Step 6: Complete the flow

flowchart TD
    Start([Wake Up]) --> Coffee{Need Coffee?}
    Coffee -->|Yes| Beans[Get Coffee Beans]
    Coffee -->|No| End([Start Day])
    Beans --> Grind[Grind Beans]
    Grind --> Brew[Brew Coffee]
    Brew --> Pour[Pour in Mug]
    Pour --> Drink[Drink Coffee]
    Drink --> Happy([Ready for Day!])

## My Thought Process

1. What's the starting point? → Wake up
2. What's the first decision? → Do I need coffee?
3. If YES, what are the steps? → Get beans, grind, brew, pour, drink
4. If NO, what happens? → Just start the day
5. What's the end state? → Ready for the day!
6. What shapes make sense?
   - Start/End = Stadium ([text])
   - Decision = Diamond {text}
   - Actions = Rectangle [text]