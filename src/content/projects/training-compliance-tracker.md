---
title: "Training records and compliance tracker"
slug: training-compliance-tracker
summary: An internal web app that imports legacy training records and gives teams one place to maintain training and review compliance.
status: prototype
featured: false
tags: [data, automation, operations]
stack: [Python, SQL Server, Excel, HR system integration]
diagram: false
order: 14
---

## Problem

Training records kept in spreadsheets are easy to update in isolation but difficult to consolidate. The project gives administrators a single place to maintain records and review training status.

## Constraints

The design needed to preserve existing records rather than require users to start over. Employee details and training records are not part of this write-up.

## Approach and Architecture

The application separates the web interface, database access, and HR-system integration. An Excel importer brings legacy records into the database, and the dashboard gives administrators a view of training and compliance. A database migration utility is included for moving from local storage to SQL Server.

## What’s interesting

- The workbook import is a dedicated migration step rather than an ongoing dependency on a spreadsheet.
- The HR integration is separated from the core records application.

## Results / Status

The repository contains an implemented web app, schema, import and migration tools, and deployment scripts. Live adoption and compliance outcomes were not measured for this write-up.

## Lessons

A replacement for a spreadsheet needs a practical migration path, not just a new interface.
