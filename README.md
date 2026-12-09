# Ra'edat Website Redesign (Frontend)

A redesign of the Ra'edat website: cleaner, easier to use, and centred on the Baraha digital community. Admins can edit and reorder the site's content without touching code, and the whole site works in both **Arabic and English**.

**Live demo:** [ADD RENDER LINK HERE]
**Backend repository:** [raedat-perfect-backEnd](https://github.com/fat7y-1/raedat-perfect-backEnd)

---

## Features

- **Bilingual site (Arabic / English):** full translation with i18next, including right-to-left layout for Arabic and automatic language detection.
- **Admin content editor:** signed-in admins can add, edit and delete the text, images and buttons on each page, in both languages.
- **Drag-and-drop reordering:** admins rearrange page sections by dragging them; the new order is saved to the database.
- **Contact inbox:** visitors send messages through the Contact Us form; admins can read, mark as read and delete them.
- **Authentication:** JWT-based sign-in, protected admin pages, password update and admin account creation.
- **Pages:** Home, About, Activities, Community, Partners, Newsletter, Contact Us.
- **Smooth UI:** animations with Framer Motion and a responsive layout for mobile and desktop.

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, Axios |
| UI | CSS, Framer Motion, @hello-pangea/dnd (drag and drop) |
| Translation | i18next, react-i18next |
| Backend | Node.js, Express, MongoDB, Mongoose, JWT, bcrypt (see backend repo) |

## Getting Started

```bash
git clone https://github.com/fat7y-1/raedat-perfect.git
cd raedat-perfect
npm install
npm run dev
```

The app expects the backend API to be running. See the [backend repository](https://github.com/fat7y-1/raedat-perfect-backEnd) for setup.

## Team

Built in one week (7–14 May 2026) by a team of four, working with feature branches and pull requests.

- **Fathy Soliman:** [LinkedIn](https://www.linkedin.com/in/fathy-soliman/) | [GitHub](https://github.com/fat7y-1)
- **Rehab Mohammed:** [LinkedIn](https://www.linkedin.com/in/reham-mohammed-alfarhan-b790322a4/) | [GitHub](https://github.com/rehabmohd03-beep)
- **Intisar Hussain:** [LinkedIn](https://www.linkedin.com/in/intisar-abdulla67) | [GitHub](https://github.com/intisarHJM)
- **Fatima BuSharar:** [LinkedIn](https://www.linkedin.com/in/fatemabusharar/)
