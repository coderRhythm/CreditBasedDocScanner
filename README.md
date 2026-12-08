# Credit-Based Document Scanner

**A full-stack document-processing prototype with authentication, scan allowances, and extracted-document history.**

[Developer portfolio](https://rhythm-sethiya-portfolio.vercel.app/) · [GitHub profile](https://github.com/coderRhythm)

## Project features

- React pages for signup, login, a home screen, and a dashboard.
- Express endpoints for document scans, scan allowances, and document history.
- JWT-related authentication code and bcrypt password handling.
- File uploads through Multer, with document-processing dependencies including pdf-parse and Mammoth.
- PostgreSQL persistence through Sequelize models and migrations.
- Generative-AI-assisted extraction code in the backend.

This is a development prototype. Scan allowances are an application feature; they are not a payment or billing integration.

## Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, React Router, Axios |
| API | Node.js, Express, Multer, JWT, bcrypt |
| Data | PostgreSQL, Sequelize |
| Document processing | pdf-parse, Mammoth, Google Generative AI SDK |

## Repository layout

| Directory | Purpose |
| --- | --- |
| **backend/** | Express routes, document processing, models, and migrations |
| **backend/config/** | Sequelize configuration |
| **credit-based-scanner/src/pages/** | Home, login, signup, and dashboard |
| **credit-based-scanner/src/components/** | Shared interface components |
| **credit-based-scanner/src/services/** | Frontend API integration |

## Local development

Use a maintained Node.js LTS release, npm, and an isolated local PostgreSQL database.

1. Clone this repository.
2. From **backend/**, run <code>npm ci</code>.
3. Configure the local database used by **models/index.js**, set your own **JWT_SECRET**, and review the AI client configuration in **server.js**. Use your own development credentials and keep them out of version control.
4. Start the backend with <code>node server.js</code>. The default backend port is **5000**.
5. In a second terminal, enter **credit-based-scanner/**, run <code>npm ci</code>, then <code>npm run dev</code>.
6. Align the API base URL in **src/services/api.js** with your backend's origin and port before testing with synthetic documents.

## Available checks

The frontend defines <code>npm run build</code> and <code>npm run lint</code>.

The backend's current <code>npm test</code> command is a placeholder that exits with an error; it is not an implemented test suite. Configuration and credentials need review before a fresh deployment.

## Author

[Rhythm Sethiya](https://github.com/coderRhythm) · [LinkedIn](https://www.linkedin.com/in/rhythm-sethiya-b2b559237/) · [Portfolio](https://rhythm-sethiya-portfolio.vercel.app/)
