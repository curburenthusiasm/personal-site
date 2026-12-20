---
title: "Freedom: local-first progress tracker"
slug: freedom-progress-tracker
summary: A browser-based tracker that separates versioned daily prompts from personal entries, with a progress dashboard and optional encrypted backup.
status: prototype
featured: false
tags: [data, product, privacy]
stack: [Astro, JavaScript, Web Crypto API, GitHub Pages]
diagram: false
order: 13
---

## Problem

A daily check-in can work well in a chat but make it hard to revisit an earlier prompt or see how the latest measurements compare with previous entries. The project brings the writing prompt, entry form, and progress view together on one page.

## Constraints

The site is statically hosted. The published prompts and the user's responses need different storage: prompts can ship as site content, while responses and measurements should not be bundled into the site.

## Approach and Architecture

Daily scripts are stored as versioned JSON files. The dashboard opens the latest script by default and lets the reader pick an earlier one from the archive or use it to prefill the date, day, and theme in a new entry.

Entries are saved in the current browser. The dashboard derives its latest measurements, entry history, and trend chart from those saved entries. Optional sync encrypts the journal in the browser before sending it to a separately configured GitHub repository intended to be private.

## What’s interesting

- The prompt archive and response storage are independent. Publishing a new prompt does not require reading or uploading any responses.
- The dashboard shows when its latest measurement was recorded, so an older entry is not mistaken for a live reading.
- After upload, the app reads back the encrypted file and checks that it matches what was sent before reporting success.

## Results / Status

The tracker and script archive are live. A test with synthetic data verified that a failed upload did not show a success message or clear the local entry. A separate clean browser profile also restored a dummy entry using a simulated storage connection. This was not a test of a personal backup.

## Lessons

A save confirmation should reflect what the storage service actually retained. Keeping the local copy available during a failed sync makes recovery possible without making cloud storage a prerequisite for writing.
