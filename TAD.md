# Technical Architecture Document

## Table of content

- [Introduction](#)
- [Tech choices (pros/cons)](#)
- [Architectural design](#)
  - [Frontend](#)
  - [Backend](#)
  - [Database](#)
  - [CI/CD](#)
- [Post mortem](#)

## Introduction

This project is the first iteration of our main school project named **Polynotes**.
The goal of this first iteration, in addition to doing this project alone in 2 months, was to 
experiment and do the first functionalities for the project.

**Polynotes** is a mix between [Notion](https://notion.so/) and [GDrive/GDoc](https://drive.google.com/)
to collaborate on _Pages_ that contains multiple type of blocks (like paragraph, heading, multicolumn table, image...).
We can also create sub-pages, send shareable links (with permissions) and synchronize data between pages with a component
called _Database_. The database can be turned into Kanban tables, calendars, TODO-list... Of course, the page editor needs to be compliant with all markdown features.

