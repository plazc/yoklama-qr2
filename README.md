# QR-Based Attendance System

A web-based attendance system built with **Next.js** that allows instructors to take attendance using QR codes. Students simply scan a QR code, enter their information, and submit their attendance.

This project was created as an experiment in modern web development and demonstrates how QR codes can simplify classroom attendance.

> **Note**
>
> The current version is a prototype. Future versions will include rotating QR tokens, session validation, authentication, and enhanced security.

---

## Features

* 📱 QR code-based attendance
* 👨‍🏫 Dedicated teacher page
* 👨‍🎓 Student attendance page
* ⚡ Built with Next.js App Router
* 🔄 REST API for attendance submission
* 🎯 Simple and lightweight interface
* ☁️ Ready for deployment on Vercel

---

## Tech Stack

* Next.js
* React
* TypeScript
* QRCode
* Vercel

---

## Project Structure

```text
app/
├── teacher/
│   └── page.tsx
├── join/
│   └── page.tsx
├── api/
│   └── join/
│       └── route.ts
└── ...
```

---

## How It Works

### Teacher

The instructor opens the **Teacher** page.

A QR code is generated and displayed on the screen.

Students scan the QR code using their mobile devices.

---

### Student

After scanning the QR code, students are redirected to the attendance page.

They enter:

* Full Name
* Student Number

The information is then sent to the backend through a POST request.

Example request:

```json
{
  "name": "John Doe",
  "studentNo": "202300001",
  "lesson": "EE4078"
}
```

If the request is accepted, attendance is successfully recorded.

---

## Running Locally

Clone the repository.

```bash
git clone https://github.com/your-username/attendance-qr.git
```

Go to the project directory.

```bash
cd attendance-qr
```

Install dependencies.

```bash
npm install
```

Run the development server.

```bash
npm run dev
```

Open your browser.

```
http://localhost:3000
```

---

## API

### POST `/api/join`

Registers a student's attendance.

Request Body

```json
{
  "name": "John Doe",
  "studentNo": "202300001",
  "lesson": "EE4078"
}
```

Example Success Response

```json
{
  "success": true
}
```

Example Error Response

```json
{
  "error": "Attendance session not found."
}
```

---

## Future Improvements

The following features are planned:

* Dynamic QR codes
* QR code refresh every 2 seconds
* One-time QR tokens
* Teacher authentication
* Student authentication
* Attendance history
* Export attendance to Excel/CSV
* SQLite or PostgreSQL integration
* Duplicate attendance prevention
* Attendance time limits
* Classroom location verification
* Responsive mobile interface
* Admin dashboard

---

## Security Ideas

To prevent attendance fraud, future versions may include:

* Rotating QR tokens
* Token expiration after a few seconds
* Server-side session validation
* One attendance per student
* Signed QR tokens
* IP or network validation
* Device fingerprint verification

---

## Deployment

The project can be deployed easily using **Vercel**.

```bash
npm run build
```

Deploy the project using the Vercel dashboard or CLI.

---

## License

This project is released under the MIT License.

---

## Disclaimer

This project was developed for educational purposes and experimentation with QR-based attendance systems. It is not intended for production use without additional security mechanisms.
