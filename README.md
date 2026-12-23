[🇧🇷 Leia em Português](README.pt-BR.md)

# Equilibriumm — Therapy and Psychiatry Appointment Management System

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge&logo=htmx&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![templ](https://img.shields.io/badge/templ-222222?style=for-the-badge&logo=go&logoColor=white)

## About the Project

**Equilibriumm** is a web application built with Go for managing appointments between patients, therapists, and psychiatrists.

The project was developed to explore web application architecture, authentication, server-side rendering, HTMX integration, PostgreSQL data persistence, and the organization of workflows across different user roles.

> This project is intended for educational and portfolio purposes. It should not be used in real healthcare settings without appropriate legal and regulatory review, adequate security safeguards, compliance with Brazil's General Data Protection Law (LGPD), and any required authorization.

## Technologies Used

- Go
- templ
- HTMX
- PostgreSQL
- JWT
- HTML
- CSS
- Jitsi Meet API

## Features

- User registration and authentication.
- JWT-based authentication.
- Separate profiles for patients, therapists, and psychiatrists.
- Scheduling of available appointment times.
- Association of patients with therapists and psychiatrists.
- Professional schedule management.
- Appointment booking and cancellation.
- Online consultations via Jitsi Meet video conferencing.
- Recording of therapeutic notes.
- Recording of psychiatric prescriptions.
- Access to patient lists for therapists and psychiatrists.
- Appointment history.
- Role-specific dashboards.

## Getting Started

Replace the placeholder repository URL with the actual GitHub repository URL before running these commands.

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd Equilibriumm
go mod tidy
cp .env.example .env
```

```bash
make migrate
make dev
```

## What I Learned

- Structuring web applications in Go.
- Server-side rendering with templ.
- Using HTMX for partial page updates.
- Implementing JWT-based authentication.
- Relational database modeling with PostgreSQL.
- Organizing a layered architecture using routes, handlers, services, and repositories.
- Integrating video conferencing through the Jitsi Meet API.

## Potential Improvements

- Update therapist and psychiatrist profiles dynamically when a patient books an appointment.
- Prevent inconsistencies between scheduled appointment dates and actual consultation dates, such as an appointment scheduled for June 10, 2026, being completed and saved on June 9, 2026.
- Eliminate the need for patients to refresh the page to receive the consultation ID when a therapist or psychiatrist starts an appointment.
- Add a rating system for therapists and psychiatrists.
- Display top-rated professionals in a dedicated section on the homepage.
- Improve the overall user interface.
- Allow users to update their personal information.
- Allow corrections to prescriptions or consultation records entered incorrectly.
- Improve form validation.
- Improve responsiveness on mobile devices.
- Add automated tests.
- Provide more detailed documentation of routes and application workflows.
- Refine access control rules for patients, therapists, and psychiatrists.
- Improve error handling and user-facing messages.

## Project Status

Completed for educational and portfolio purposes. Future improvements are documented above.

## License

The source code is publicly available. A license has not yet been specified.
