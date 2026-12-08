# Borrowhood

Borrowhood is a campus sharing platform for Bulacan State University (BulSU) students. Instead of buying school items that only get used for a semester, students can lend, rent, and borrow what they need from one another, such as books, calculators, lab gowns, and art supplies. Every user signs in with a verified account, so you know you're dealing with a fellow student. Items are exchanged through in-person handovers on campus, which keeps transactions simple and personal. The goal is to save students money, cut down on waste, and build a more helpful school community.

## Setup

### 1. Clone the repo

1. Run `git clone https://github.com/Minstrels13/Borrowhood.git`.
2. Run `cd Borrowhood`.

### 2. React + Vite setup

1. Install a supported Node.js LTS version; this project requires Node.js 22.12 or later.
2. Copy `.env.example` to `.env` on your computer.
3. Install dependencies with `pnpm install --frozen-lockfile`.
4. Start the development server with `pnpm dev`.
5. Open `http://127.0.0.1:5173` in your browser.

Stack: React 19, Vite 7, and the Supabase JavaScript client.

### 3. Supabase setup

1. Create a Supabase project.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in your `.env` file.

### 4. Vercel setup

1. Import the repository into Vercel.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the project's Environment Variables settings.
3. Deploy the project.
