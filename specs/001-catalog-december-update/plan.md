# Implementation Plan: December Catalog Update

## Summary
Update the production catalog from the approved CSV rows and photographs. Keep the current site template.

## Technical Context
Use the existing pnpm workspace, CSV generator, product cards and cart logic. Apply a version query for the replaced #12 photo in all existing rendering locations.

## Constitution Check
Source of truth, isolated scope, media provenance and validation are covered.

## Project Structure
Catalog and generator are under apps/frontend/nis-boutique-catering. Existing public/images hosts the photos.

## Validation
Check generated records and media bytes, run the existing test suite and build, sync Drive, release from main and verify the live catalog and asset names.
