# Smart Public Issue Management System

An AI-assisted web platform designed to help citizens report civic issues and help responsible officers organize, review, and manage complaints.

> **Project status:** Under development. Some workflows and integrations require further testing and validation. This repository should be updated with verified implementation details as development progresses.

## Overview

The Smart Public Issue Management System aims to provide a structured digital workflow for civic grievance reporting and complaint handling. Citizens can submit and track complaints, while officers can review assigned complaints and update their status. AI services are designed to assist with complaint analysis, severity estimation, and image-based recognition of selected civic issues.

## Key capabilities

- Citizen authentication and complaint submission.
- Complaint tracking and status updates.
- Officer-side complaint management.
- AI-assisted complaint text classification and severity estimation.
- Department recommendation and complaint routing.
- Image-based detection of selected civic issues using a trained YOLO model.

Availability of individual features may vary while integration and testing are in progress.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI service | Python, FastAPI |
| Computer vision | Ultralytics YOLO, OpenCV |
| API communication | REST APIs |

## Repository structure

The intended high-level structure is:

```text
Smart-Public-Issue-Management-System/
├── frontend/          # React application
├── backend/           # Express API and database models
├── ai-service/        # FastAPI service and AI inference
├── docs/              # Report, diagrams and project documentation
├── .gitignore
└── README.md
```

The folders should be populated from the corresponding project directories. Do not create empty placeholder modules and describe them as implemented.

## AI image classes

The trained detection model is intended to recognize these classes:

1. Damaged Electrical Poles
2. Damaged Road Signs
3. Garbage
4. Fallen Trees
5. Potholes

Model artifacts and datasets may be large. Review their licenses and GitHub file-size limits before committing them. Consider Git LFS or a documented download procedure for large files.

## Getting started

Setup instructions will be added after the actual frontend, backend, and AI-service dependency files are committed. In general, each service must be configured with its own environment variables and dependencies.

Never commit secrets, database credentials, API keys, access tokens, or private user data. Use local `.env` files and provide safe `.env.example` templates instead.

## Development notes

- Verify each service independently before integrating it.
- Keep environment-specific configuration out of source control.
- Document model provenance, dataset licenses, and training configuration.
- Add screenshots and API examples only after verifying the relevant workflows.

## Academic project

**Project title:** Smart Public Issue Management System

This project explores the use of web technologies and AI-assisted processing to support digital civic issue reporting and complaint management.
