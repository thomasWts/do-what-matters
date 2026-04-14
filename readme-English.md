# DoWhatMatters

DoWhatMatters is a small personal project for mapping daily tasks into a 2D space.

The core idea is simple:

Sometimes I feel that I have a lot of things I want to do, but at a specific moment, I still do not know what I should do **right now**.  
After talking with GPT and reflecting on my own habits, I found that many of the things I want to do are high-energy tasks, such as:

- learning reinforcement learning theory
- reading papers and source code
- preparing project presentations
- writing reports or summaries

These things are important, but they are often hard to start when I am not in a good mental state.

I also found that I naturally prefer **input-oriented tasks** (learning, understanding, reading, exploring), while I tend to avoid **output-oriented tasks** (writing, presenting, organizing, expressing, delivering).  
So I want to build a small tool to visualize tasks in a way that is closer to my real experience.

## Core Idea

Each task is mapped to a 2D coordinate:

- **x-axis**: startup difficulty
- **y-axis**: input-output tendency

### x-axis: startup difficulty

- close to **-1**: light tasks, easy to start, suitable for low-energy moments
- close to **0**: medium difficulty, suitable for normal states
- close to **1**: heavy tasks, require focus and good mental energy

### y-axis: input-output tendency

- close to **-1**: input-oriented tasks, such as reading, learning, understanding
- close to **1**: output-oriented tasks, such as writing, presenting, organizing, expressing

This project is not meant to build a perfectly objective task classification system.  
It is more like building a personal task map:

- Why do I keep delaying certain things?
- Why do some tasks feel easier to start than others?
- Am I really making progress, or just doing a form of high-quality procrastination?
- What kind of task is more suitable for my current state?

## Planned Features

### Stage 1
Build a simple UI that shows a 2D quadrant / coordinate map.

- manually input a task name
- manually assign `(x, y)`
- draw the task as a point on the graph

### Stage 2
Improve the UI and interaction.

- better layout
- better visual design
- cleaner input / output flow
- a tool that I actually want to use

### Stage 3
Train a lightweight model that takes a task description as input and predicts its `(x, y)` coordinate.

Possible idea:
- a text encoder
- a small regression / projection head
- output: `(x, y)`

### Stage 4
Integrate the model into the UI.

Possible workflow:
- input task name
- input estimated time
- get predicted `(x, y)`
- draw the point automatically

Different visual attributes may represent different meanings:

- **color**: category
- **size**: time / importance / urgency
- **shape**: task type

### Stage 5
Possible future extensions:

- reverse mode: input `(x, y)` and recommend a possible task
- personal history tracking
- state-aware suggestions
- more customized task representations

## Why this project?

This project is not just a task manager.

It is an attempt to make the following questions more visible:

- what I can do right now
- what I keep avoiding
- what kind of tasks I naturally lean toward
- how my current state affects my choices

I hope this can become a small system that helps me see my own behavior more clearly.

## Current Status

Still at a very early stage.  
Right now the main goal is to build a simple first version and make the idea visible.

## Notes

This is a personal project, so the design may be subjective and highly personalized.  
The goal is not to create a universal productivity framework, but to build something that is actually useful for me.