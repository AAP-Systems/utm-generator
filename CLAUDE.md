# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project shape

Single-file static web app: `index.html` contains the markup, inline CSS (in `<style>`), and inline JS (in `<script>`). No build step, no package manager, no dependencies beyond Google Fonts loaded via CDN (Fraunces + Instrument Sans). No test suite.

To run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).

## What it does

Generates UTM-tagged URLs by appending `utm_source`, `utm_medium`, `utm_campaign`, and optional `utm_content` query parameters to a base URL. UI is in Romanian. Built around the `URL` / `URLSearchParams` browser APIs — no manual query string concatenation.

## Conventions worth preserving

- **UI language is Romanian.** All user-facing strings (labels, placeholders, errors, button text) are in Romanian. Keep new copy in Romanian unless explicitly told otherwise.
- **`utm_source` and `utm_medium` are fixed dropdowns**, not free text — this is intentional to keep tagging consistent across campaigns. Adding a value means editing the `<option>` lists in `index.html`.
- **Default placeholder URL is `https://my.allaboutparenting.ro`** — this is the user's domain. Don't replace it with a generic `example.com` placeholder.
- **Design tokens live in `:root` CSS variables** (`--bg`, `--ink`, `--accent`, etc.) — change colors there, not at usage sites.
- **Clipboard write has a `document.execCommand('copy')` fallback** for browsers/contexts where `navigator.clipboard` is unavailable. Keep the fallback if you refactor the copy handler.

## Mod de lucru cu mine

- Comunică-mi în română.
- Sunt marketer, nu developer. Explică-mi codul în termeni simpli când fac modificări la cerere.
- Înainte de modificări mari (peste 20 de linii), arată-mi un plan scurt.
- Nu adăuga librării sau dependențe noi fără să mă întrebi.
- Dacă propui o soluție alternativă față de cea pe care am cerut-o, explică-mi de ce.
- După fiecare modificare acceptată de mine, fă automat `git add .` și `git commit` cu un mesaj descriptiv în română care să reflecte ce s-a modificat. Mesajul să fie scurt (max 70 caractere) și clar.

## When making changes

Since everything is in one file, keep the three sections (style / markup / script) clearly separated. Form-validation errors render into the single `#error` element via `aria-live="polite"` — reuse it instead of adding new error containers.
