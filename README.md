# Conference Ticket Generator

A responsive, single-viewport web application that generates personalized conference tickets with instant form validation, live avatar previews, and client-side PNG ticket exports.

## Table of Contents

- [Overview](#overview)
  - [Features](#features)
  - [Live Links](#live-links)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Author](#author)

## Overview

**Conference Ticket Generator** lets attendees register for Coding Conf by uploading a profile photo and entering their details to generate a customized event pass with a unique ticket ID.

### Features

- **Strict Single-Viewport Layout (`100vh`):** Designed to keep both the registration form and the generated ticket view centered and contained within the screen without vertical scrolling.
- **Real-Time Form Validation:**
  - Blocks numeric characters (`0-9`) in real time on the Full Name field.
  - Enforces required inputs and email formatting before ticket generation.
  - Validates avatar file uploads (JPG/PNG up to 500KB) with instant thumbnail previews.
- **Edit Info Workflow:** Allows users to return from the ticket screen to the registration form with their previously entered inputs and uploaded photo intact.
- **Client-Side PNG Export:** Uses the HTML5 `<canvas>` API to render the ticket template, user avatar, attendee details, and rotated ticket number into a downloadable `.png` image.

### Live Links

- **Live Demo:** [https://conferenceticket-peach.vercel.app/]
- **Source Code:** https://github.com/osithecannon/conference-ticket-generator-main

## Tech Stack

- **HTML5:** Semantic structure and form validation attributes
- **CSS3:** Custom HSL color variables, Flexbox layout, layered SVG background patterns, and keyframe animations
- **Vanilla JavaScript:** DOM state toggling, regex input filtering, File/Object URL previews, and `<canvas>` image rendering
- **Deployment:** Vercel

## How It Works

1. **Enter Details:** Upload an avatar image and fill in your Full Name, Email Address, and GitHub Username.
2. **Generate Ticket:** Submitting the form assigns a randomized 5-digit ticket ID (`#XXXXX`), populates the ticket view, and transitions smoothly from the form.
3. **Edit or Download:** Click **Edit Info** to update any field, or click **Download Ticket** to export `coding-conf-ticket.png` directly to your device.

## Getting Started

To run the project locally:

```bash
git clone [https://github.com/osithecannon/conference-ticket-generator-main.git](https://github.com/osithecannon/conference-ticket-generator-main.git)
cd conference-ticket-generator-main
