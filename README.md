# MicroNotes

MicroNotes is a simple, full-stack notes application built to demonstrate the basics of a MERN-like stack (without the database). It features a React frontend and an Express/Node.js backend. 

Notes are stored in-memory on the server, meaning they persist while the server is running but will reset upon a server restart.

## Features

*   **Create Notes:** Add new notes with a title and content.
*   **View Notes:** See a list of all saved notes fetched from the backend.

## Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

## Getting Started

This project is split into two parts: the `client` (frontend) and the `server` (backend). You will need to run both simultaneously in separate terminal windows.

### 1. Backend Setup (Server)

1. Open a terminal and navigate to the `server` folder:
   ```bash
   cd server
   ```
2. Install the required dependencies:
   ```bash
   npm install
   ```
   *(Note: Make sure you have initialized npm and installed `express` and `cors` if not already in your package.json)*
3. Start the Express server:
   ```bash
   node server.js
   ```
   The server will start running on `http://localhost:5000`.

### 2. Frontend Setup (Client)

1. Open a **new** terminal window and navigate to the `client` folder:
   ```bash
   cd client
   ```
2. Install the React dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. Open your browser and navigate to the local URL provided by Vite (usually `http://localhost:5173`).

## Screenshot

![alt text](image.png)

## Tech Stack

*   **Frontend:** React, Vite
*   **Backend:** Node.js, Express