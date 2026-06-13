# Immersive Object Manipulation Tool

A self-service XR object manipulation tool developed for Autodesk VRED, allowing reviewers to reposition objects and manage visibility directly from within immersive review sessions.

---

# Overview

During VR/XR design reviews, reviewers often need to:

- Move components
- Adjust object positions
- Hide or show parts
- Validate alternative layouts

Traditionally, these actions required support from an engineer operating VRED externally.

This tool removes that dependency by providing direct object control within the immersive environment.

---

# Problem Statement

Traditional workflow:

1. Reviewer identifies required change
2. Reviewer requests engineer assistance
3. Engineer navigates scene hierarchy
4. Engineer adjusts transforms
5. Reviewer resumes evaluation

This interrupts the review process and reduces efficiency.

---

# Solution

The tool integrates directly into the Autodesk VRED XR menu and enables reviewers to:

- Select scene objects
- Move objects along X, Y, and Z axes
- Adjust movement speed
- Toggle object visibility
- Move objects to origin
- Inspect updated layouts immediately

without leaving the XR session.

---

# Features

## XR Menu Integration

Accessible directly from the Autodesk VRED immersive interface.

## Object Selection

Browse and select scene objects from a dedicated XR panel.

## Real-Time Object Movement

Move objects along:

- X Axis
- Y Axis
- Z Axis

## Adjustable Movement Speed

Supports both precise and large-scale positioning.

## Visibility Management

Show and hide scene objects without navigating scene hierarchies.

## Live Position Feedback

Displays object coordinates during manipulation.

## Move to Origin

Quick reset of selected objects.

---

# Workflow

```text
XR Reviewer
      │
      ▼
Open XR Tool
      │
      ▼
Select Object
      │
      ▼
Move / Hide / Show
      │
      ▼
Validate Design
      │
      ▼
Continue Review
```

---

# Technologies

| Technology | Purpose |
|------------|----------|
| Python | Core Development |
| Autodesk VRED | XR Environment |
| PySide6 | User Interface |
| VRED Scenegraph API | Object Management |
| Qt Timers | Continuous Movement |

---

# Engineering Applications

- Automotive Design Reviews
- Interior Packaging Studies
- Layout Validation
- Component Placement
- XR Collaboration Sessions
- Digital Prototype Evaluation

---

# Benefits

- Eliminates dependency on support engineers
- Improves reviewer autonomy
- Accelerates review workflows
- Simplifies scene manipulation
- Maintains immersion during evaluations

---

# Future Improvements

- Controller-based object grabbing
- Multi-object manipulation
- Undo/Redo system
- Object grouping
- Alignment snapping
- AI-assisted positioning

---

# Author

Praveen Mark

Automation Engineer | XR Developer | Engineering Workflow Automation