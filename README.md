# ummah_connect

# 1. Group Members :
  Izzuddin Nurasheed b. Abd Rashid 2226833 - Responsible for writing section 2 - 5
  Muhammad Danish Hakimi b. Nuar 2224997 - Responsible for section 6 - 8
  Muhammad Ghaz b. Khairi 2229607 - Responsible for section 9 - 11

# 2. Group title : Ummah_connect

# 3. Introduction :
   Problem Statement -> By visiting the mosque, you will always notified of future events by your local mosque, but what if you are unable to come because of personal issues, how would someone gain information of it, of course you can ask someone that attends the mosque, but what hypothetically he is also unaware? With modern technology, this issue that may be once in a few month can help resolved or at least make life more easier.
    Motivation -> This is one of the ways to invite people to go pray at the mosque and attend to the activities more, by knowing what is coming by simply opening their phone. This app is also easier for mosque staff to inform any sudden changes of the event easier.
    Relevance -> AI's existence can help individual or group of people to promote their product or even to create a product to sell. We can take the same concept with our local mosque, specifically to invite people to come attend their event, for example, a special ustaz from far away come to our mosque to do a sunat prayer together and give a lecture (ceramah).

# 4. Objectives : 
  Main objective of this app is to simplify the mosque staff's job easier by allowing them to give updates and promote events by using their device whenever and wherever they are, they don't need to be waiting for the next prayer to tell them about what's coming up and easily share their event through the app.

# 5. Target Users:
  This app targets mosque's staffs and local community of the mosque for easier communication or feedback between each other.

# 6. Features & Functionalities

| Module | Features | Main UI components |
|---|---|---|
| Authentication | Register, log in, log out, member and organiser roles | Forms, validators, snack bars |
| Events | Live list, search, details | GridView, cards, search field |
| Organiser | Create, edit, delete, poster upload | Form, dropdown, date and time pickers |
| RSVP | Join, cancel, capacity limit, My RSVPs | Buttons, ListView |
| Announcements | Read, post, delete | Cards, dialog |

# 7. UI Mock Up

```
[1 Login]            [2 Event list]       [3 Event details]
+----------------+   +----------------+   +----------------+
| UmmahConnect   |   | Title   [icons]|   | <  Edit Delete |
|    (logo)      |   | [Search      ] |   | [Poster]       |
| [Email       ] |   | +------------+ |   | Event title    |
| [Password    ] |   | |  Poster    | |   | Date and time  |
| (  Log in    ) |   | | Title/date | |   | Venue          |
| Create account |   | +------------+ |   | 1 of 100 taken |
+----------------+   |            (+) |   | (    RSVP    ) |
                     +----------------+   +----------------+

[4 Event form]       [5 My RSVPs]         [6 Announcements]
+----------------+   +----------------+   +----------------+
| <  New event   |   | <  My RSVPs    |   | < Announcements|
| [Title       ] |   | * Event, date  |   | +------------+ |
| [Venue       ] |   | * Event, date  |   | | Title      | |
| [Capacity    ] |   |                |   | | Message    | |
| [Category   v] |   |                |   | +------------+ |
| (Date) (Poster)|   |                |   |                |
| (    Save    ) |   |                |   |            (+) |
+----------------+   +----------------+   +----------------+
```

# 8. Architecture and Technical Design
```mermaid
flowchart TD
  UI[Screens and widgets] --> P[AppAuth provider]
  UI --> S[Event, RSVP and Announcement services]
  P --> A[Firebase Authentication]
  P --> F[Cloud Firestore]
  S --> F
```

```
lib/
  core/       router
  models/     event
  providers/  app_auth
  services/   event, rsvp, announcement
  widgets/    rsvp_button
  screens/    auth, events, organiser, rsvp, announcements, home
```

- **State management:** Provider for login state and role, `StreamBuilder` for live Firestore data, `setState` for local screen state.
- **Navigation:** `go_router` with named routes and a login redirect.
- **Packages:** provider, go_router, firebase_core, firebase_auth, cloud_firestore, image_picker, intl.
- **Media:** posters are compressed with `image_picker` and stored as bytes in Firestore.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
