# SmartTrip NYC — Crowd-Aware Urban Itinerary Planner

An itinerary planner for New York City that factors crowd levels into trip planning, helping users build day plans that avoid the busiest times and places.

> This repository is a project showcase. SmartTrip NYC was built during a 12-week summer research practicum at University College Dublin, and the source code lives in our team repository, so it is not published here. This page documents what we built, how it works, and my contribution as front-end lead.

![SmartTrip NYC explore places with crowd-aware map](screenshots/explore-places.png)

## What it does
- Builds personalised city itineraries for New York City
- Factors crowd awareness into planning so users can avoid peak congestion
- Provides secure user accounts with authenticated, protected areas of the app
- Explore places with ratings and current busyness ratings, shown on an interactive map with high/medium/low crowd markers
- Generate a trip with AI from a short prompt, or plan manually
- Timed itinerary view with recommended visit times based on busyness, plus Saved Places
- Export itinerary stops to Google Maps
- Discover trending NYC places through integrated TikTok videos

## Screenshots

**Explore Places — search, filters, busyness ratings and crowd markers on the map**
![Explore places](screenshots/explore-places.png)

**Generate your trip with AI**
![AI trip generator](screenshots/ai-trip-generator.png)

**Timed itinerary with recommended visit times and Google Maps export**
![Itinerary](screenshots/itinerary.jpg)

**Trending NYC places on TikTok**
![TikTok trending places](screenshots/tiktok-trending.jpg)

## Tech stack
- **Front end:** React, responsive UI, reusable modular components, state management
- **APIs:** Integrated with Spring Boot and Flask REST APIs built by the team
- **Authentication:** JWT authentication with protected routes

## Architecture
The React front end consumes REST APIs from the team's backend services, with JWT-based authentication securing user sessions and protected routes. The UI is built from reusable modular components with centralised state management, and is fully responsive across devices.

## My contribution
- Led front-end development across the 12-week research practicum, delivering a fully functional itinerary planner
- Built the responsive UI and integrated it with the team's REST APIs
- Implemented JWT authentication and protected routes
- Structured the codebase around reusable modular components and state management

## What I learned
- Leading a front-end workstream end to end, from planning to delivery
- Integrating a React application with multiple backend services
- Implementing token-based authentication and route protection
- Designing component architecture that stays maintainable as features grow

## Connect
- Portfolio: https://portfolio-charansingu.vercel.app
- LinkedIn: https://www.linkedin.com/in/charan-singu/
