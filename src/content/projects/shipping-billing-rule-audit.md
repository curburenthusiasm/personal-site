---
title: "Shipping billing-rule audit"
slug: shipping-billing-rule-audit
summary: A Python audit that checks shipping orders against expected carrier billing rules and reports exceptions in a reviewable CSV.
status: prototype
featured: false
tags: [shipping, automation, audit]
stack: [Python, REST API, CSV]
diagram: false
order: 15
---

## Problem

A shipment can have the right carrier and still be configured to bill the wrong party. The audit looks for that mismatch before anyone treats a shipping record as evidence of who should pay.

## Constraints

Billing rules can vary by order and carrier. The check is read-only and does not change orders, carrier accounts, or bills.

## Approach and Architecture

The tool pulls shipping orders for a selected date range, normalizes carrier values, determines the expected billing treatment and compares it with the setting on each order. It writes mismatches to a CSV for follow-up.

## What’s interesting

- Expected and recorded billing are separate fields, so an exception gives the reviewer a concrete difference to investigate.
- Normalizing carrier labels keeps naming differences from being mistaken for policy differences.

## Results / Status

The repository contains the audit logic and CSV output path. It checks order settings, not settled invoices. No savings or recovered charges are claimed.

## Lessons

Configuration checks and invoice reconciliation answer different questions. Keeping them separate makes the results easier to act on.
