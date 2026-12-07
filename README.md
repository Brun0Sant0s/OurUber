<a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/hero.webp" width="100%" alt="OurUber: ride-hailing app for clients and drivers. React Native, Expo, TypeScript, Firebase, Google Maps."></a>

<p align="center">
  A ride-hailing app where the same account can request rides as a client or take them as a driver.<br>
  Built with <b>React Native</b>, <b>Expo</b>, <b>TypeScript</b> and <b>Firebase</b>.
</p>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/01-overview-dark.svg">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/headers/01-overview-light.svg" width="100%" alt="01 Overview"></a>
</picture></h2>

OurUber connects people who need a ride with drivers nearby. A client picks the pickup and destination on the map and sends a request; drivers see open requests in real time, answer with an estimated pickup time, and the client accepts or rejects the offer. From there both sides follow the ride on the same live status until it is completed and rated.

Each user has one account and switches between **client** and **driver** mode with a toggle in the header.

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/02-screens-dark.svg">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/headers/02-screens-light.svg" width="100%" alt="02 Screens"></a>
</picture></h2>

<a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/screens.webp" width="100%" alt="Screens: launch, ride request on the map, open requests for drivers, driver offer, trips history and profile."></a>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/03-features-dark.svg">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/headers/03-features-light.svg" width="100%" alt="03 Features"></a>
</picture></h2>

**Client**
- Pick pickup and destination on a Google Map, with the address filled in from the location (reverse geocoding).
- Receive driver offers with the estimated pickup time and accept or reject them.
- Follow the ride live, confirm it at the end and rate the driver from 1 to 5 stars, with an optional comment.

**Driver**
- See open requests in real time, with origin, destination and the client's details.
- Send an offer with an estimated pickup time, calculated from the distance to the client. An offer that is not answered within 3 minutes expires.
- Start and complete the ride, and build an average rating from the clients' reviews.

**Both**
- One status flow shared by both sides: `pending → negotiating → accepted → in_progress → completed`, or `cancelled` / `expired`.
- In-app notifications when a request, offer or status changes.
- One active ride at a time: while a user has a ride in progress, they cannot create or accept another.
- Trips history grouped by state, and a profile with client and driver statistics.
- Email sign-up, sign-in and password reset, with the session kept between launches.

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/04-tech-stack-dark.svg">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/headers/04-tech-stack-light.svg" width="100%" alt="04 Tech stack"></a>
</picture></h2>

| Area | Tools |
| --- | --- |
| App | React Native 0.81, React 19, TypeScript, Expo SDK 54 |
| Navigation | Expo Router 6 (file-based routes, typed routes) |
| Backend | Firebase Authentication, Cloud Firestore (real-time listeners) |
| Maps and location | react-native-maps (Google provider), expo-location |
| UI | Reanimated, lucide-react-native, expo-haptics, segmented control |
| Validation | zod |

```
app/
├── (auth)/        welcome, sign-in, sign-up, forgot-password
└── (tabs)/        home, active ride, trips, profile
src/
├── api/           Firebase setup
├── components/    screens and shared UI
├── contexts/      ride notifications
├── hooks/         auth, ride requests, offers, active ride, trips, profile
├── types/         users and services
└── utils/         distance between coordinates
```

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/05-run-locally-dark.svg">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/headers/05-run-locally-light.svg" width="100%" alt="05 Run locally"></a>
</picture></h2>

Requirements: a current Node.js LTS, and an Android or iOS device with Expo Go, or an emulator.

```bash
npm install
npx expo start
```

Then press `a` for Android, `i` for iOS, or scan the QR code with Expo Go.

The app connects to the Firebase project set in `src/api/firebaseConfig.ts`. To run it against your own project, create a Firebase app with Email/Password authentication and Firestore enabled, and replace the config in that file.

<br>

<p align="center"><sub>Made by <a href="https://brun0sant0s.github.io/myCV/">Bruno Santos</a> · <a href="https://github.com/Brun0Sant0s">GitHub profile</a></sub></p>
