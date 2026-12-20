---
title: "Statement-to-receipt reconciliation"
slug: statement-receipt-reconciliation
summary: A Python workflow that turns emailed PDF statements into a transaction checklist and flags receipts that need follow-up.
status: prototype
featured: false
tags: [automation, data, operations]
stack: [Python, Outlook, pdfplumber, HTML]
diagram: false
order: 16
---

## Problem

Matching a statement to supporting receipts is repetitive, especially when transactions and receipts arrive as separate emails with different wording.

## Constraints

A statement PDF is not a clean data feed, and a likely receipt match is not proof. The report needs to keep missing and uncertain items visible.

## Approach and Architecture

The script locates the statement attachment, extracts transaction rows, normalizes vendor text, and searches designated mail folders for candidate receipts. It generates an HTML summary that separates found receipts from items that need review.

## What’s interesting

- The statement is the starting point, so a transaction can appear in the report even when no receipt is present.
- The report gives the reviewer one place to work through exceptions instead of repeating the same mailbox search.

## Results / Status

The statement parser, receipt lookup, and summary generator are implemented. This write-up does not claim that every receipt can be matched or that the results replace accounting review.

## Lessons

Start from the list that should be complete, then search for supporting evidence. A missing match is a useful result.
