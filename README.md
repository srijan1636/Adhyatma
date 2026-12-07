# Adhyatma

A full-stack mindfulness and spiritual wellness web application built to help users explore curated content, track personal reflections, and manage their daily practice through a clean, distraction-free interface.

**Live Demo:** [adhyatma.vercel.app](https://adhyatma.vercel.app)

## Features

- **User Authentication:** Secure sign-up and session management powered by NextAuth.js with `bcrypt` password hashing.
- **Persistent Storage:** MongoDB and Mongoose data models storing user profiles, saved items, and activity history.
- **Responsive State Management:** Global client state managed with React Context for smooth, instant UI updates.
- **Modern Full-Stack Architecture:** Built end-to-end in TypeScript with Next.js and Tailwind CSS for fast performance across desktop and mobile.

## Tech Stack

- **Framework:** Next.js, TypeScript
- **Styling:** Tailwind CSS
- **State Management:** React Context
- **Database:** MongoDB, Mongoose
- **Authentication:** NextAuth.js, bcrypt
- **Deployment:** Vercel

## Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/srijan1636/adhyatma.git](https://github.com/srijan1636/adhyatma.git)
   cd adhyatma
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root folder:
   ```env
   MONGODB_URI="your_mongodb_connection_string"
   NEXTAUTH_SECRET="your_random_secret_string"
   NEXTAUTH_URL="http://localhost:3000"
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
