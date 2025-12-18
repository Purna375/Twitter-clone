# Twitter Clone

A full-stack social media application inspired by Twitter, built with Next.js, MongoDB, and Tailwind CSS.

## Features

- **User Authentication**: Secure login and registration using NextAuth
- **Post Creation**: Create and share posts with text content
- **Like System**: Like and unlike posts
- **Follow System**: Follow and unfollow other users
- **User Profiles**: View user profiles with their posts and follower counts
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS
- **Real-time Updates**: Dynamic feed updates

## Tech Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: NextAuth.js
- **Styling**: Tailwind CSS with PostCSS

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd twitter-clone-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env.local` file in the root directory with the following variables:
   ```env
   MONGODB_URI=mongodb://localhost:27017/twitter-clone
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your-secret-key
   ```

   For production, update `NEXTAUTH_URL` to your deployment URL.

4. **Start MongoDB**

   Make sure MongoDB is running on your system.

5. **Run the development server**
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

1. **Register/Login**: Create an account or log in with existing credentials
2. **Set Username**: After login, set your unique username
3. **Create Posts**: Share your thoughts by creating posts
4. **Interact**: Like posts and follow other users
5. **Explore**: View the home feed and user profiles

## Project Structure

```
├── components/          # Reusable React components
├── hooks/              # Custom React hooks
├── lib/                # Utility libraries (MongoDB, Mongoose setup)
├── models/             # Mongoose models (User, Post, Like, Follower)
├── pages/              # Next.js pages and API routes
│   ├── api/            # API endpoints
│   └── [username]/     # Dynamic user profile pages
├── public/             # Static assets
└── styles/             # Global styles
```

## API Endpoints

- `GET /api/posts` - Fetch posts for home feed
- `POST /api/posts` - Create a new post
- `GET /api/users` - Search users
- `POST /api/like` - Like/unlike a post
- `POST /api/followers` - Follow/unfollow a user
- `POST /api/profile` - Update user profile
- `POST /api/upload` - Upload images

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by Twitter
- Built with Next.js and MongoDB