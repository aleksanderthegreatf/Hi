# MyHome - Parental Control & Teacher Management App

## Overview

MyHome is a comprehensive platform designed for families and educators to manage app usage, screen time, and student activity. The app provides:

### For Parents/Guardians:
- **App Restrictions**: Set time limits, downtimes, and complete bans on specific apps
- **Screen Time Tracking**: Monitor how much time children spend on specific apps and when
- **Request System**: Children can request additional time or use special family codes
- **Family Chat**: In-app messaging for family members
- **Location Tracking**: Real-time location monitoring of children
- **SOS Signal**: Emergency alert system for immediate family notification

### For Teachers:
- **Class Management**: Create and manage student classes
- **Screen Monitoring**: View student screens in real-time (all apps)
- **Google Integration**: Connect student Google accounts to see open tabs
- **App Restrictions**: Set restrictions for classroom devices
- **Chat**: In-class messaging

### Core Features:
- Free family/class creation
- Role-based accounts (Parent, Child, Guardian, Teacher, Student)
- Real-time notifications
- Multi-device support

---

## Tech Stack

- **Frontend**: React Native (iOS/Android)
- **Backend**: Node.js + Express
- **Database**: Firebase (Realtime Database & Firestore)
- **Authentication**: Firebase Auth
- **Real-time Communication**: Firebase Realtime Database
- **Hosting**: Firebase/AWS
- **Location Services**: Native APIs + Google Maps API

---

## Project Structure

```
myhome/
├── backend/              # Node.js Express API
├── frontend/             # React Native mobile app
├── docs/                 # Documentation
├── .gitignore
├── LICENSE
└── CONTRIBUTING.md
```

---

## Getting Started

### Prerequisites
- Node.js v16+
- npm or yarn
- Firebase project setup
- React Native development environment

### Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Configure your Firebase credentials in .env
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm react-native start
```

---

## Features & Roadmap

See ROADMAP.md for detailed feature breakdown and development timeline.

---

## Security & Privacy

See SECURITY.md for security practices and privacy policies.

---

## Contributing

Contributions are welcome! Please read CONTRIBUTING.md for guidelines.

---

## License

MIT License - See LICENSE for details.

---

## Support

For issues, questions, or feature requests, please create a GitHub issue.
