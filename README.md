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
Login Screen
<img width="512" height="1010" alt="Login Screen" src="https://github.com/user-attachments/assets/6fa213b8-a5fc-44bc-831c-1061f61547c3" />

Event List
<img width="513" height="1023" alt="Event list" src="https://github.com/user-attachments/assets/7fa6af61-80a4-4474-9fd0-1a94601c2bf0" />

Event Details
<img width="507" height="1015" alt="Event details" src="https://github.com/user-attachments/assets/c8d7f044-d53c-4e90-a0ac-a20ebcd2b94d" />

Event Form
<img width="511" height="1018" alt="Event form" src="https://github.com/user-attachments/assets/c9fff09a-fbe8-493c-9e26-8b038c12e37b" />

My RSVPs
<img width="510" height="1017" alt="My RSVPs" src="https://github.com/user-attachments/assets/7b081982-e2b7-4fb0-8ca8-fcbc5f9c7e27" />

Announcements
<img width="505" height="1016" alt="Announcements" src="https://github.com/user-attachments/assets/eb93241b-8bd3-4d3a-b14c-94d3ec07eb71" />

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
