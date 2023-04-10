# Git Commit Style Guide

This document outlines the Git commit style guide for StanLab's VR simulation team working with C# and Unity. The purpose of this guide is to establish a standard for writing clear, consistent, and informative commit messages throughout the simulation team. Adhering to this guide will improve the readability of our Git history, making it easier for team members to understand and collaborate on projects.

## 1. Structure

A Git commit message consists of three parts: the subject line, an optional body, and an optional footer. The subject line should be a brief, imperative statement summarizing the changes made in the commit. The body should provide additional context and detail if necessary. The footer can include metadata such as issue tracking numbers, co-authors, or acknowledgements.

### 1.1 Subject Line

* Limit the subject line to 50 characters.
* Begin with a capital letter.
* Use the imperative mood (e.g., "Add," "Update," "Remove").
* Do not end with a period.

#### Example: 
    Add player movement script to main character

### 1.2 Body

* Separate the body from the subject line with a blank line.
* Wrap lines at 72 characters.
* Use the body to explain the "what" and "why" of the commit, not the "how."
* Use complete sentences and proper punctuation.
* Use markdown syntax for formatting.

#### Example:
    Implement enemy AI behavior for patrolling

    This commit introduces a new enemy AI behavior script for patrolling in the game. 
    The script allows enemies to move between predefined waypoints and react to the player's presence.

    Related: #32

### 1.3 Footer

* Separate the footer from the body (if present) with a blank line.
* Use a consistent format for metadata, such as "Issue: #123" or "Co-authored-by: [name@example.com](mailto:name@example.com)."
* Do not include metadata in the subject line or body.

#### Example:
    Update Unity to version 2021.2.7f1

    This commit updates the Unity version to 2021.2.7f1, addressing several performance issues and bug fixes in the engine.

    Issue: #45

## 2. Commit Content Guidelines

### 2.1 Atomic Commits

* Make each commit a single, self-contained change.
* Avoid combining unrelated changes in a single commit.
* Split large changes into multiple, smaller commits when possible.

### 2.2 Clear and Concise Messages
* Use clear and concise language to describe the changes made in the commit.
* Avoid using vague terms like "fix" or "update" without providing additional context.
* Include any relevant issue numbers or references to external documentation.

### 2.3 Consistent Terminology
* Use consistent terminology across commit messages.
* Stick to the project's established conventions and vocabulary.

## 3. Specific Examples

### 3.1 Feature Implementation

    Add health pickup system for player

    This commit adds a health pickup system to the game, allowing the player to collect health items to restore their health points. 
    The system includes a pickup prefab, a health pickup script, and a player health manager script.

    Issue: #60

### 3.2 Bug Fix

    Fix incorrect rotation of animated characters

    This commit fixes an issue where animated characters were incorrectly rotating during certain animations. 
    The fix involves adjusting the character's local rotation in the animation controller.

    Issue: #74

### 3.3 Code Refactoring

    Refactor weapon management system for modularity

    This commit refactors the weapon management system to make it more modular and easier to extend. 
    The system has been divided into separate classes for weapon handling, shooting, and ammo management, making it easier to maintain and adapt for different weapons and use cases.

    Related: #85

### 3.4 Documentation Update

    Update Unity project setup instructions in README

    This commit revises the project setup instructions in the README file to better reflect the current Unity version and project dependencies. 
    Updates include new installation steps, asset import instructions, and a troubleshooting section.

    Issue: #92

### 3.5 Dependency Update

    Upgrade TextMeshPro to version 3.0.6

    This commit updates the TextMeshPro dependency to version 3.0.6, addressing several performance improvements and bug fixes in the package.

    Issue: #105


### 3.6 Test Addition or Update

    Add unit tests for the inventory system

    This commit introduces a suite of unit tests for the inventory system, covering various scenarios such as adding items, removing items, and checking item quantities. These tests help ensure the reliability and correctness of the system.

    Related: #115

# 4. Finally

By adhering to this Git commit style guide, our organization will create a more organized and easily navigable Git history, improving the overall quality and maintainability of our projects. Encourage your team members to follow these guidelines and establish a culture of clear communication and collaboration.