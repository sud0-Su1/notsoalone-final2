# NotSoAlone — Find Your People. Find Your Game.

**NotSoAlone** is a cross-platform sports community application built with Flutter and Supabase. It helps people discover nearby players, find teammates, organize sports matches, host events, and build new friendships through shared interests in sports.

Whether you're looking for someone to play badminton with, joining a football match, organizing a weekend cricket game, or finding a local sports community, NotSoAlone brings players and opportunities together in one platform.

The idea is simple: **No one should have to play alone just because they cannot find people to play with.**

---

## Project Overview

NotSoAlone combines sports discovery, location-based player matching, event management, and social networking into a single application.

The application is designed to make it easier to:

- Find people who enjoy the same sports.
- Discover nearby players, matches, and activities.
- Create and participate in sports events.
- Chat with other players and build communities.
- Organize group activities and meet new people.
- Keep important medical and emergency contact information in a dedicated profile section.

## Core Features

### 1. Multi-Sport Discovery

Explore a catalogue of sports and activities based on your interests.

- Browse sports and activities.
- Find players with similar interests.
- Explore local sports communities.
- Discover matches and activities for selected sports.
- Filter player discovery by sport.

### 2. Nearby Player Discovery

Find potential teammates and sports partners around your location.

- Location-based player discovery.
- Interactive map-based exploration.
- Nearby athlete discovery.
- Sport-based filtering.
- Location-aware player matching.

The app uses device location and Supabase queries to retrieve nearby player information.

### 3. Sports Events & Match Hosting

Create and organize sports activities with other players.

- Host matches, tournaments, and sports meetups.
- Add event titles and descriptions.
- Select a sport and venue.
- Set event date and timings.
- Define the maximum number of participants.
- Add event images.
- Select locations using an interactive map.
- Configure free or paid participation.

### 4. Event Discovery

Explore sports events and connect with people participating in them.

- Browse available matches.
- Discover activities in the local area.
- View match information and participant details.
- Join available matches.
- Find opportunities to play with other people.

### 5. Real-Time Chat & Social Communities

Sports are better when shared with others. NotSoAlone includes communication features designed to help players connect.

- Match-based chat rooms.
- Group creation.
- Add members to sports groups.
- Group conversations.
- Coordinate games and activities.
- Connect with people who share similar interests.

### 6. Player Profiles

Create a profile that represents you as a player.

- Set up and edit your profile.
- Add a profile picture.
- Manage personal and sports-related information.
- Set your preferred sport.
- Build your identity within the sports community.

### 7. Medical ID & Emergency Information

NotSoAlone includes a dedicated Medical ID section to help users maintain important emergency-related information.

Users can add:

- Blood group.
- Address.
- Emergency contact number.
- Medical conditions.

The information is stored in the user's profile through Supabase.

**Privacy note:** Medical and emergency information is sensitive personal data. A production release should enforce strict database access policies, consent, and appropriate safeguards. The feature should not be treated as an emergency response service.

### 8. Identity Verification Concept

The application includes an Aadhaar-style identity verification interface intended to support verified player profiles and improve community trust.

The current implementation is a demonstration flow, not a real UIDAI verification integration. A production implementation would require an authorized verification provider and appropriate consent and security controls.

### 9. Free & Paid Event Support

Event creation includes the ability to configure free or paid participation.

The codebase also includes a UPI launch service and a prototype payment interface. Production payment processing, transaction confirmation, refunds, and payment reconciliation require a secure payment provider and server-side verification.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Flutter, Dart |
| Backend | Supabase |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL |
| Maps | Flutter Map |
| Coordinates | LatLong2 |
| Location Services | Geolocator, Geocoding |
| Notifications | Flutter Local Notifications |
| Media | Image Picker |
| Networking | HTTP |
| Payment App Integration | UPI Intent, URL Launcher |
| UI | Material Design, Custom Flutter Widgets |

## Application Architecture

The application follows a Flutter frontend and Supabase backend approach.

```text
              NotSoAlone Application
                       |
                       v
              Flutter Frontend
                       |
          +------------+-------------+
          |            |             |
          v            v             v
      Discovery      Events        Social
      & Players     & Matches     Communities
          |            |             |
          +------------+-------------+
                       |
                       v
                Supabase Backend
                       |
          +------------+-------------+
          |            |             |
          v            v             v
      Supabase      PostgreSQL     Realtime
       Auth          Database      Messaging
          |
          v
      Location & Profile Services
```

## Project Structure

```text
notsoalone-final2/
│
├── android/                     # Android platform
├── ios/                         # iOS platform
├── web/                         # Web platform
├── windows/                     # Windows platform
├── macos/                        # macOS platform
├── linux/                        # Linux platform
│
├── assets/
│   └── images/                  # Application images and assets
│
├── lib/
│   │
│   ├── main.dart                # Application entry point
│   │
│   ├── screens/                 # Application screens
│   │   ├── home_screen.dart
│   │   ├── explore_screen.dart
│   │   ├── all_sports_screen.dart
│   │   ├── nearby_players_screen.dart
│   │   ├── discovery_map_screen.dart
│   │   ├── create_event_screen.dart
│   │   ├── create_group_screen.dart
│   │   ├── group_chats_screen.dart
│   │   ├── chat_room_screen.dart
│   │   ├── profile_screen.dart
│   │   ├── edit_profile_screen.dart
│   │   ├── medical_id_screen.dart
│   │   └── match_details_screen.dart
│   │
│   ├── services/                # Backend and device services
│   │   ├── supabase_service.dart
│   │   ├── location_service.dart
│   │   ├── notification_service.dart
│   │   └── upi_service.dart
│   │
│   ├── theme/                   # Application theme
│   │   └── app_theme.dart
│   │
│   └── widgets/                 # Reusable UI components
│
├── test/                        # Flutter tests
│
├── pubspec.yaml                 # Dependencies and configuration
├── pubspec.lock
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK
- Dart SDK compatible with the project's SDK constraint
- Android Studio or Visual Studio Code
- Git
- A Supabase project for backend-connected functionality

### 1. Clone the Repository

```bash
git clone https://github.com/halcyron/notsoalone-final2.git

cd notsoalone-final2
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Supabase

The application uses Supabase for authentication, database operations, chat, player information, and event management.

Configure your own Supabase project before running the application.

The current development configuration is initialized in:

```text
lib/main.dart
```

Update the Supabase project URL and public client key for your environment. Never include a Supabase service-role key in a Flutter application or commit privileged credentials.

The backend must also contain the required database tables, policies, and RPC functions used by the application.

### 4. Run the Application

```bash
flutter run
```

To check available devices:

```bash
flutter devices
```

### 5. Run Tests

```bash
flutter test
```

## Backend Requirements

The current application code interacts with Supabase tables including:

| Table | Purpose |
|---|---|
| profiles | Player profiles, location and medical information |
| matches | Sports matches and events |
| match_participants | Match participation |
| messages | Match and group chat messages |
| group_chats | Sports communities and groups |
| group_members | Group membership |

The application also references location-related database functions, including:

```text
get_nearby_users
update_profile_location
```

Configure the corresponding database functions, permissions, indexes, and Row Level Security policies in your Supabase project.

The repository's Flutter code alone does not provision the complete backend schema.

## Platform Support

The repository includes Flutter platform projects for:

- Android
- iOS
- Web
- Windows
- macOS
- Linux

Flutter enables a shared application codebase across these platforms. However, individual plugin capabilities, location permissions, notifications, and external app integrations can differ by platform. Each target should be built and tested independently before being considered production-ready.

## Security & Production Readiness

NotSoAlone handles user profiles, location information, messages, and potentially sensitive medical information.

Before production deployment, important safeguards include:

- Strong Supabase Row Level Security policies.
- Secure handling of authentication sessions.
- User consent and controls for location sharing.
- Privacy controls for medical and emergency information.
- Abuse reporting, blocking, and moderation.
- Real identity verification through an authorized provider.
- Server-verified payment processing and refunds.
- Secure handling of event and participant data.

The current Aadhaar and payment screens contain prototype functionality and should not be used as proof of identity verification or successful financial transactions.

## Future Improvements

- Expand and standardize the sports catalogue.
- Improve player matching using skill level, availability, and distance.
- Add advanced event search and filters.
- Introduce event reminders and calendar integration.
- Complete one-to-one messaging and richer group communication.
- Integrate a production-ready payment gateway.
- Implement compliant identity verification.
- Improve emergency contact and medical information controls.
- Add player ratings, reviews, and community moderation.
- Expand automated testing and CI/CD workflows.

## Contributing

Contributions, ideas, and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request.

## License

This project is licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for the complete license text.

SPDX-License-Identifier: Apache-2.0

---

**NotSoAlone — Find your people. Find your game.**

Built with Flutter and Supabase.
