# I12learn worksheet system

A tool I built and run for **I12learn**, a tutoring business, that turns past exam papers into a searchable question bank and generates personalised practice worksheets with matching mark schemes.

> **About the code.** The source repository is private. It works directly on exam-board past papers and mark schemes, which are the boards' copyright, and on student records. This page describes what the system does and how it is built. I'm happy to walk through the code on request.

## What it does

A tutor, or anyone using the request form, chooses a **level, subject, topic, target number of marks and student**. The system picks questions that add up as close as possible to the target and **skips any question that student has already been given**. It then produces two print-ready PDFs: a worksheet with renumbered questions, and the matching mark scheme.

## The question bank

| | |
|---|---|
| Questions | **2,037**, each with its marks, topic, detailed topic, text and answer |
| Levels | A Level (1,193), AS Level (714), GCSE (130) |
| Subjects | Maths (pure, statistics, mechanics) and GCSE Chemistry |
| Exam boards | AQA, OCR MEI, Pearson Edexcel, OCR A |
| Topic structure | A prerequisite graph of 32 topics and 60 edges, built from the DfE A level content and the board specifications and checked to be acyclic |

## How it works

```
Past papers (PDF) ──► extraction pipeline ──► question bank ──► worksheet engine ──► worksheet + mark scheme PDFs
                      split, crop, text,       (spreadsheet,      pick by topic and
                      marks, topic tags         CSV and JSON)      marks, no repeats
                                                                          ▲
                              desktop app · local web app · web form ─────┘
```

**1. Extraction pipeline.** Python scripts split each paper and mark scheme into one PDF per question. They detect question boundaries from the page layout, crop away headers and margins, and extract question text, images and mark totals. Each board's layout needed its own handling, so there is a diagnostic script for each format and an audit step that flags questions with missing answers or marks.

**2. Topic tagging.** Every question is tagged with a topic and a detailed topic. A prerequisite graph links topics, so a student's gaps can be traced back to earlier material.

**3. Worksheet engine.** This is a stand-alone Python module. It:
- filters the bank and shuffles eligible questions, so repeat worksheets differ
- fills the target number of marks
- excludes everything in the student's history
- stitches the question PDFs together, re-renders each question number so the worksheet reads 1, 2, 3…, and builds the matching mark scheme
- logs each worksheet against the student

**4. Three ways to use it**
- **Desktop app** (Tkinter), packaged as a Windows executable with PyInstaller for tutors who don't use Python.
- **Local web app** (Flask) with a guided Level → Subject → Topic → Marks → Student flow.
- **Automated requests.** A Google Form takes worksheet requests. A scheduled GitHub Actions job reads new responses through the Google Forms API, builds each worksheet and emails the PDFs to the requester.

## Tech

Python · pypdf · PyMuPDF · openpyxl · Flask · Tkinter · PyInstaller · Google Forms API · GitHub Actions · HTML/CSS (business website)

## My role

I designed and built the system end to end, from extracting the question bank to delivering worksheets automatically. I also run operations at I12learn.
