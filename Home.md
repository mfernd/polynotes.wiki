**Technical Architecture Document**

## Table of content

- [Introduction](#introduction)
- [Tasks](#tasks)
- [Technical choices (pros & cons)](/lapsus-ord/polynotes/wiki/1.-Technical-choices)
  - [Frontend](/lapsus-ord/polynotes/wiki/1.-Technical-choices)
  - [Backend](/lapsus-ord/polynotes/wiki/1.-Technical-choices)
- [Architectural design](/lapsus-ord/polynotes/wiki/2.-Architectural-design)
  - [Frontend](/lapsus-ord/polynotes/wiki/2.-Architectural-design#frontend)
  - [Backend](/lapsus-ord/polynotes/wiki/2.-Architectural-design#backend)
  - [Database](/lapsus-ord/polynotes/wiki/2.-Architectural-design#database)
  - [CI/CD](/lapsus-ord/polynotes/wiki/2.-Architectural-design#cicd)
- [Post mortem](/lapsus-ord/polynotes/wiki/3.-Post-mortem)

## Introduction

This project is the first iteration of our main school project named **Polynotes**.
The goal of this first iteration, in addition to doing this project alone in 2 months, was to 
experiment and do the first functionalities for the project.

**Polynotes** is a mix between [Notion](https://notion.so/) and [GDrive/GDoc](https://drive.google.com/)
to collaborate on _Pages_ that contains multiple type of blocks (like paragraph, heading, multicolumn table, image...).
We can also create sub-pages, send shareable links (with permissions) and synchronize data between pages with a component
called _Database_. The database can be turned into Kanban tables, calendars, TODO-list... Of course, the page editor needs to be compliant with all markdown features.

## Tasks

- [x] Manifesto & CGU page
- [x] JWT Authentication
- [x] Form validation
- [x] Email verification after registering for an account

- [x] Simplified profile with a logout button
- [x] My Workspace
  - [x] Tiles of recent pages
  - [x] File Explorer (minimal version - at least name, size, creation/last updated)
- [x] Vertical navbar
  - [x] Shared With Me, recent, trash and stared are not actionable
  - [x] "+ Create" button should create a new page when clicked

- [x] Pages
- [ ] Sub-pages
- [ ] Editor
  - [x] Rich text & markdown features
  - [x] Basic blocks (paragraphs, headers, lists)
  - [ ] Image block (by url)
  - [ ] Multi-column blocks
- [ ] Database & Views

- [x] Shareable page, can be read or modifiable by an ~~anonymous user~~ *authenticated user
- [x] Sharing content to anonymous through links
- [ ] Choosing between Readable and Modifiable for now (= permissions)

- [ ] CI/CD
- [x] Deployed app