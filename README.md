<div align="center">

# Haryana Student Career Guide

**Bilingual (Hindi and English) career guidance for Class 10 students in Haryana. One HTML file, works offline.**

<p><img<img src="docs/demo.gif" alt="Choosing IT, entering 78% and Kaithal district, then reading the career suggestions" width="340"></p>

[![Live demo](https://img.shields.io/badge/Live%20demo-Open%20the%20guide-16a34a?style=for-the-badge)](https://maffi-devi.github.io/Haryana-Student-Career-Guide/haryana-student-guide.html)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#tech-stack)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://maffi-devi.github.io/Haryana-Student-Career-Guide/haryana-student-guide.html)

</div>

## About

After Class 10, most students in small Haryana towns choose a stream based on what friends pick. This guide asks three things, the student's interest, Class 10 percentage and district, and answers with a suggested stream, three realistic jobs with salary ranges, a related Haryana government job and the next step to take. It is written in the mix of Hindi and English that students actually speak.

It is a single self-contained file, so it can be shared on WhatsApp or a pen drive and opened on any phone without internet.

## Features

| Module | What it does |
| --- | --- |
| Career guide | 23 interest areas × 3 score bands (75%+, 50–74%, 30–49%) = about 207 career paths, each with stream, three jobs and salary, a government job and next steps |
| District context | All 22 districts of Haryana, with local institutes and HSSC, HPSC, Rozgar Mela and HSDM references |
| Language help | Hindi → English and English → Hindi translation with word-by-word breakdown, examples and a simple-explanation mode |
| Free Q&A | More than 55 common student questions, answered by keyword matching |

## How it works

```mermaid
flowchart LR
    A[Interest<br>23 areas] --> D[Career lookup]
    B[Class 10 %] --> C{Score band}
    C -->|75+| D
    C -->|50-74| D
    C -->|30-49| D
    E[District] --> D
    D --> F[Stream + 3 jobs + salary<br>Govt job + next step]
```

All data and logic live inside `haryana-student-guide.html`: no server, no external fonts or scripts, no tracking.

## Tech stack

HTML5, CSS3 (mobile-first), vanilla JavaScript, hosted free on GitHub Pages.

## Run locally

Download `haryana-student-guide.html` and open it in any browser. Nothing to install.

## Author

**Maffi Bhall** · [Portfolio](https://maffi-devi.github.io/) · [LinkedIn](https://www.linkedin.com/in/bhallmaffi/) · [GitHub](https://github.com/Maffi-Devi)

Made for students of Haryana, for educational use.
