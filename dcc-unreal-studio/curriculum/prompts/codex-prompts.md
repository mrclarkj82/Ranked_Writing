# Future Codex Phase Prompts

These placeholders will become detailed implementation prompts after Phase 1 source-of-truth curriculum infrastructure is reviewed.

## Phase 2: Scaffold Firebase React App

Create the initial React, Vite, and TypeScript application scaffold for DCC Unreal Studio, connect it to Firebase Hosting conventions, and load lesson seed data in a development-safe way without implementing authentication yet. TODO: Write the detailed implementation prompt after curriculum data is approved.

## Phase 3: Implement Google SSO and Roles

Add Firebase Authentication with Google SSO and role-aware access patterns for students and teachers, while avoiding exposure of student data across accounts. TODO: Define role model, Firestore user document shape, and route protection requirements.

## Phase 4: Student Today Page and Lesson Workflow

Build the student-facing Today page that renders bell ringer, video segment, slides link, assignment, evidence checklist, and exit ticket from lesson data rather than hardcoded lesson pages. TODO: Define Firestore lesson query behavior and class schedule logic.

## Phase 5: Assignment Evidence Uploads

Implement student evidence uploads using Cloud Storage for Firebase and Firestore metadata records, with conservative file validation and student-specific access. TODO: Define accepted file types, upload limits, and teacher review workflow.

## Phase 6: Teacher Dashboard

Create a teacher dashboard for viewing lesson progress, submitted evidence, exit ticket responses, and class-level completion patterns. TODO: Define teacher permissions, dashboard views, and export needs.

## Phase 7: Quiz System

Build a quiz system that renders structured quiz data, records attempts, supports teacher review, and avoids exposing answers to students before completion. TODO: Define quiz attempt schema and grading behavior.

## Phase 8: Student Portfolio

Create a portfolio system where students can curate selected Unreal screenshots, walkthroughs, reflections, and final project evidence for review or showcase. TODO: Define portfolio data model, privacy expectations, and export format.

