Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Project Overview
Jam Find is a web application that helps musicians discover nearby musicians and coordinate jam sessions or collaborations. Users can create posts describing the type of musicians they are looking for and communicate through direct messaging.

The goal of Jam Find is to reduce the friction musicians experience when trying to other musicians in their local area.

---

# Project Scope

## Problem Being Solved
Musicians often struggle to find collaborators in their local area. Existing tools such as social media groups or classified websites and craiglist are not designed specifically for musicians and lack meaningful filters.

Jam Find solves this problem by providing:

- Location-based musician discovery
- Structured posts for jam opportunities
- Direct messaging between musicians
- Profiles with relevant information

This allows users to quickly find nearby collaborators who share similar musical interests.

---

## In Scope (Current MVP)

The current version of Jam Find includes the following core features:

### User Accounts
- User registration and authentication
- User profile creation and editing
- Ability to specify instruments and genres

### Posts
- Users can create posts describing jam opportunities
- Posts include:
  - Title
  - Description
  - Location
  - Timestamp
  - Likes
- Posts appear in a discovery feed

### Location-Based Discovery
- Users can view posts within a geographic radius
- Users can edit the radius size
- Posts are filtered using geoqueries

### Messaging
- Users can message each other from posts or profiles
- Messaging supports:
  - Real-time interaction
  - Creating conversations
  - Viewing message threads
  - Sending messages

### Media & Reviews
- Users can attach a photo and an audio sample to posts
- Photo thumbnails are generated and displayed in the feed
- Users can leave star ratings and text reviews on other users' profiles
- Review aggregates (average rating, review count) are maintained on each profile

### Application Architecture
- React + Vite frontend
- Firebase Authentication
- Firestore database
- Firebase Storage for post and profile media
- Location-based queries

---

## Out of Scope (Current Version)

The following features are not included in the current MVP but may be added in future iterations:

- Group messaging
- Push notifications
- Native mobile applications
- Advanced musician recommendation algorithms
- Admin moderation dashboards

---

# Functional Requirements

## Profile Management
The system must allow users to:

- Create an account
- Log in securely
- Create and edit a user profile
- Set attributes such as genres, instruments + skill on their profiles
- Delete their account, which cascades: marks the user's reviews as "Deleted User", deletes reviews left against the user, and removes their media from Firebase Storage

## Posts
The system must allow users to:

- Create Posts 
- View posts from other users in a discovery feed
- Open individual posts to view details
- Attach a photo (with generated thumbnail) and an audio sample to a post
- Delete their own posts, with associated media removed from Firebase Storage

## Messaging
The system must allow users to:

- Start a conversation with another user
- Send messages
- View conversation threads
- Delete a conversation, including cascading deletion of all associated messages

## Location Filtering
The system must:

- Associate each post with a geographic location
- Allow filtering of posts within a specified radius

---

# Non-Functional Requirements

## Performance

| Feature | Target |
|-------|------|
| Feed load time | < 2 seconds |
| Message send latency | < 1 second |
| Geoquery response time | < 500 ms |


## Reliability

- System uptime target: **99% availability**
- Failed requests should remain below **1%**

## Security

- Users must be authenticated before posting, messaging, or viewing profiles
- Access control must be enforced through backend rules
- Sensitive user data must be stored securely

## Usability

- A new user should be able to create a post in **under 2 minutes**
- Navigation between feed, post creation, and messaging should be intuitive

---

# User Stories

### Discovery
As a musician, I want to see posts from nearby users so that I can connect and collaborate with them.
As a traveling musician, I want to be able to view and create posts in different locations.

### Posting
As a musician, I want to create a jam session post so that other musicians can join my project.
As a musician, I want to be able to create a post just for sharing music/content.

### Messaging
As a musician, I want to message another user so we can coordinate a collaboration.

### Profile
As a musician, I want to create a profile with my instruments and genres so others can determine compatibility.
As a musician, I want to be able to update my profile if I learn a new instrument.

---

# Key Metrics

| Metric | Target |
|------|------|
| Feed load time | < 2 seconds |
| Message delivery latency | < 1 second |
| Geoquery response time | < 500 ms |
| Error rate | < 1% |
| Supported users | 200–400 MAU |

---

# Project Risks

## Geoquery Performance
**Risk:** Location queries may become slower as the number of posts increases.  
**Impact:** Feed loading delays.  
**Mitigation:** Use indexed geolocation fields and limit query radius.

## Messaging Read Costs
**Risk:** Messaging may generate high numbers of Firestore reads.  
**Impact:** Free-tier limits may be exceeded.  
**Mitigation:** Optimize read patterns and reduce unnecessary queries.

## Low User Density
**Risk:** If there are few users in a region, the platform becomes less useful.  
**Impact:** Reduced user engagement.  
**Mitigation:** Focus on local communities during early adoption.