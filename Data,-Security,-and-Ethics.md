# Data, Security, and Ethics

Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Overview

Jam Find is designed to help musicians connect safely and responsibly. Even as a student project, we take data protection, privacy, and ethical design seriously. This page explains what data we collect, how we protect it, and how we reduce potential risks.

## What Data We Collect

Jam Find collects only the data necessary to allow musicians to connect and collaborate.

## User Account Data

* Name

* Email address

* Authentication credentials managed by Firebase 

* Unique User ID

## Profile Data

* Instruments played and skill level for each

* Preferred genres

* Years of Experience

* Location

* Short biography

* Optional profile picture

**Activity Data**

* Posts created by the user

* Messages sent and received

* Reviews and ratings

This data supports core features such as profile management, posts, messaging, and reviews.

## What We Do Not Collect

**Jam Find does not collect:**

* Payment information

* Government identification numbers

* Banking details

* Social security numbers

* Sensitive personal data unrelated to music collaboration

We limit data collection to what is necessary to reduce risk and protect user privacy.

## Authentication and Authorization

Jam Find uses Firebase Authentication for secure login and registration.

Security features include:

* Email and password authentication

* Email verification for new accounts

* Authentication tokens required for protected API routes

* Only authenticated users can view profiles, create posts, send messages, and leave reviews

Unauthorized users cannot access private user information.

## Security Practices

* Backend APIs validate user identity before processing requests

* Users can only edit or delete their own data

* Database access is restricted through security rules

* Unique User IDs link posts, messages, and reviews

Our goal is to prevent unauthorized access and protect user information.

## Logging and Monitoring

**For the MVP:**

* Backend errors are logged during development

* Manual testing validates core user flows

* Critical paths such as registration, profile editing, posting, and messaging are tested before release

Advanced monitoring tools are not currently implemented, but stability testing is performed before each release.

## Ethical Considerations

Jam Find connects real people, so ethical responsibility is important.

Harassment and Misuse Risk

Users interact through messaging and reviews. There is potential for misuse or harassment.

**Mitigation strategies include:**

* Accounts are required for all interactions
* A user rating and review system allows patterns of harassment, unreliability, or misconduct to be visible to others.
* Future versions may include moderation tools

## Fair Access

Jam Find does not lock messaging or core features behind paywalls. This promotes equal access for musicians regardless of income.

## Accountability

Reviews are connected to user accounts to discourage anonymous abuse.

## Privacy Considerations

* Only necessary profile information is displayed publicly

* Users control what appears on their profile

* Users can edit or delete their profiles

* Email addresses are not publicly displayed

* Private messages are visible only to the participants

Users maintain control over their own data.

## Inclusivity and Accessibility

**Jam Find supports inclusivity by:**

* Allowing musicians of all experience levels

* Supporting multiple genres and instruments

* Providing location-based discovery

* Using clear and simple interface design

Future improvements may include additional accessibility features such as improved keyboard navigation and screen reader support.
