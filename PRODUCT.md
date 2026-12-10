# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Shoppers standing at a touch-screen kiosk inside a shopping mall. They want to find which stores on a given floor sell what they are looking for (for example, clothing) and where those stores are.

## Product Purpose

An interactive 3D directory of the stores in a three-floor shopping mall. The shopper picks a floor (1, 2 or 3) and a type of product; the matching stores are highlighted and every other store turns transparent, so the answer is visible at a glance on the model.

It is a demo to pitch to a mall or client, to show what such a directory could look like. Success means the pitch audience understands the idea immediately and can imagine it with their own mall.

## Positioning

A wayfinding kiosk where the floor plan itself is the search result: filtering by product type reshapes the 3D model rather than returning a text list.

## Operating Context

- Used standing at a public touch-screen kiosk, by people passing through, without instructions.
- Shown during a pitch meeting as a demo.

## Capabilities and Constraints

- Single static page (`index.html`) using Three.js from a CDN; no build step.
- Floor selector (1, 2, 3); multi-select filter by product category; text search by store name or product; tap a store to see its floor, unit number and products.
- Must work by touch (drag to rotate, pinch to zoom).
- Must be available in Spanish and English, with a way to switch. Currently Spanish only.
- Store data comes from the mall's own store list ("Creación de locales", Oct 2022): 139 stores across Sótano 1 and Pisos 1–3, with name, category, level and unit only. Contact details in that file are never shown. Floor layouts are generated from the unit counts, not drawn from real floor plans.

## Evidence on Hand

- No real mall data, logo, floor plans, photos or brand assets yet.
- Do not invent real brand names, testimonials, client names or results for the pitch.

## Product Principles

- The model answers the question: a shopper should see where to go without reading a list.
- Understandable in seconds by a passer-by at a kiosk.
- The page labels its data source (store list, Oct 2022). Layouts are schematic, not real floor plans.
