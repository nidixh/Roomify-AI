# Roomify AI

Roomify AI is an AI-powered architecture and interior visualization web application that helps users upload room images, generate redesigned concepts, and compare before-and-after results in a clean interactive interface.

The project is built with React Router, TypeScript, and Puter services for authentication, storage, and AI-powered image generation. It is designed as a modern web app with a simple user flow: sign in, upload an image, generate a redesigned concept, and review the transformed output.

## Overview

The goal of Roomify AI is to make architectural and interior idea exploration more accessible. Instead of relying only on imagination, users can upload an image of a room or space and generate visual design concepts directly in the browser.

The application includes a clean landing experience, authentication flow, upload handling, AI image generation, and a comparison view for reviewing the original image against the generated result.

## Features

- User authentication with Puter
- Image upload interface for room and space photos
- AI-generated design visualization workflow
- Before-and-after comparison slider
- Project saving and retrieval through Puter worker endpoints
- Responsive and modern UI built with React Router and TypeScript
- Docker support for containerized deployment

## Tech Stack

### Frontend
- React Router
- React
- TypeScript
- Vite
- CSS

### Backend and Services
- Puter Authentication
- Puter AI
- Puter Workers
- Puter File/Project handling

### Tooling
- Node.js
- npm
- Docker

## Project Structure

```text
.
├── app/
│   ├── app.css
│   ├── root.tsx
│   ├── routes.ts
│   └── routes/
│       ├── home.tsx
│       └── visualizer.$id.tsx
├── components/
│   ├── Navbar.tsx
│   ├── Upload.tsx
│   └── ui/
│       └── Button.tsx
├── lib/
│   ├── ai.action.ts
│   ├── constants.ts
│   ├── puter.action.ts
│   ├── puter.hosting.ts
│   ├── puter.worker.js
│   └── utils.ts
├── public/
│   └── favicon.ico
├── Dockerfile
├── package.json
├── package-lock.json
├── react-router.config.ts
├── tsconfig.json
├── type.d.ts
└── vite.config.ts
```

## How It Works

1. The user opens the application and signs in through Puter authentication.
2. After signing in, the user uploads an image of a room or space.
3. The uploaded image is processed through the application workflow.
4. AI generation is triggered using Puter AI services.
5. The generated design output is displayed in the visualizer.
6. The user can compare the original and generated images using the comparison slider.
7. Project data can be saved and loaded through Puter worker endpoints.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm

## Installation

Clone the repository:

```bash
git clone https://github.com/nidixh/Roomify-AI.git
cd Roomify-AI
```

Install dependencies:

```bash
npm install
```

## Running the App Locally

Start the development server:

```bash
npm run dev
```

The app should then be available at:

```text
http://localhost:5173
```

## Environment Notes

This project uses Puter-based services for authentication, AI generation, and worker-based project handling.

If you are running locally, make sure your local configuration supports the Puter integration your app depends on. If authentication or uploads are not responding, the issue is usually related to Puter session handling, service availability, or local environment configuration rather than the UI itself.

## Build for Production

To create a production build:

```bash
npm run build
```

## Preview Production Build

To preview the production build locally:

```bash
npm run preview
```

## Docker

Build the Docker image:

```bash
docker build -t roomify-ai .
```

Run the Docker container:

```bash
docker run -p 3000:3000 roomify-ai
```

## Main Functional Modules

### Authentication
The application uses Puter authentication to manage user sign-in and session state.

### Upload System
Users can upload images through the upload component. Upload behavior is tied to authentication status, so uploads are only available after a successful sign-in.

### AI Visualization
The app uses AI-powered generation to create new design concepts from uploaded room images.

### Project Management
Project save, list, and retrieval functionality is handled through worker endpoints.

### Comparison View
The visualizer route displays a comparison interface so users can review the original and generated images side by side.

## Use Cases

- Interior design concept exploration
- Architecture and renovation idea generation
- Room redesign previews
- Early-stage visual experimentation for spaces
- Portfolio demonstration of an AI-powered visualization workflow

## Known Notes

- Login and upload features depend on Puter services working correctly
- AI generation requires the relevant Puter functionality to be available
- Project saving and loading depend on the configured worker endpoints
- Some editor warnings related to CSS at-rules may come from Tailwind/PostCSS-style syntax being interpreted as plain CSS by the editor

## Future Improvements

- Add project sharing functionality
- Add more design style presets
- Improve error handling and user feedback
- Add loading states and notifications across all major actions
- Support multiple image uploads or project galleries
- Expand project metadata and history management

## Why This Project Matters

Roomify AI demonstrates how a modern frontend can be combined with external authentication, storage, worker logic, and AI generation services to create a practical user-facing application. It is a good example of integrating TypeScript, React Router, and cloud-like services into a usable product workflow.

## Author

Nidish Kumar

GitHub: https://github.com/nidixh

## License

This project is for educational and portfolio purposes unless otherwise specified.
