# ngEvents: Angular event planner app

**An Angular 15 single-page app for browsing and planning tech conference events: see upcoming events with date, time, price and venue, open an event's details, create new events and sessions with validated forms, and log in to edit a user profile.**

| Upcoming events | Event details |
|---|---|
| ![Upcoming Angular Events list with event cards showing date, time, price and location](docs/screenshots/list.png) | ![Event details page with event logo, date, time, price and address](docs/screenshots/details.png) |
| **Create an event** | **Create a session** |
| ![New Event form with name, date, time, price, location, online URL and image fields](docs/screenshots/new.png) | ![Create Session form with name, presenter, duration, level and abstract](docs/screenshots/session.png) |

> Screenshots show the app's built-in sample events. There is no backend: data lives in memory in `EventService`.

## Features

- **Event list** loaded through a route resolver, with event cards highlighting early or late start times.
- **Event details** page; unknown event IDs are sent to a 404 page by a route guard.
- **Create event** with a template-driven form; a `canDeactivate` guard warns before you leave a form with unsaved changes.
- **Create session** with a reactive form: required fields and a 400-character limit on the abstract.
- **Login and profile**: a mock auth service signs you in, and a lazy-loaded user module lets you edit your first and last name with validation.
- Toast notifications through a wrapped `toastr` service.

## Tech stack

Angular 15 (components, routing with resolvers and guards, lazy-loaded modules, template-driven and reactive forms), TypeScript, RxJS, ngf-bootstrap theme and toastr.

## Run it locally

```bash
npm install
npm start          # ng serve, http://localhost:4200
npm run build      # production build in dist/
npm test           # Karma unit tests
```

No environment variables or backend are needed. `misc/event-data.js` holds the same sample data in a form you can load into `json-server` if you want to add a REST backend later.

## Project layout

```
src/app/
  events/events-list/          event list and event thumbnail card
  events/event-details/        event details, session list, create-session form
  events/create-event/         create-event form
  services/                    event data, auth, route resolver and guard, toastr wrapper
  user/                        login page and the lazy-loaded profile module
  nav/                         navigation bar
  errors/404.component.ts      not-found page
  model/                       event, session and user models
src/assets/images/             event logos
misc/event-data.js             sample data
```
