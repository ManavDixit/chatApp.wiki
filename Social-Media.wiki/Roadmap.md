# 🚧 Roadmap

This page outlines the confirmed development phases for the MERN Social Media App.

---

## 🛤️ Development Journey

The project began with a focus on building secure and scalable core features:

### 🔐 Authentication First

* Implemented secure user registration using hashed email verification links.
* Instead of storing unverified users in the database, a verification link is sent to the user's email using a hashed token (via Crypto).
* Once verified, the actual user document is created, ensuring database cleanliness.

### 📝 Posts & Media Uploads

* Built a post creation flow with text, image, and video support.
* Integrated `Multer` to handle media file uploads and store them locally on the server.
* Videos are served using HTTP range headers to stream them in chunks — solving the issue of downloading the entire video before playback.

### 📄 Core Pages

* Developed the **Post Page** and **Profile Page**.
* Enabled post interactions: Like, Comment, Share.
* Used Mongoose schemas to store followers/following as arrays of user IDs inside the user document — enabling fast access and relationship queries.

---

## 🔜 Phase 1: Core Enhancements (Short-Term)

This phase focuses on improving the user experience and adding essential social features. The goal is to make the app feel more like a real social platform and improve usability.

* [ ] Add public Explore page with trending/latest posts
* [ ] Enable real-time notifications for likes/comments/follows (Socket.IO)
* [ ] Add save/bookmark post feature
* [ ] Limit upload size for video/image files
* [ ] Improve responsive design on mobile

---

## 🛠️ Phase 2: Advanced Features (Mid-Term)

In this phase, we’ll expand on core functionality by adding moderation tools, advanced user interactions, and improved discovery features. These upgrades will make the app more interactive and manageable.

* [ ] Group chat with typing indicator and unread markers
* [ ] Notification center with read/unread toggle
* [ ] Report system for posts and users
* [ ] Add admin dashboard (ban, review reports, view metrics)
* [ ] Improve search system (filter by hashtags, users, content)

---

## 🚀 Phase 3: Performance & Scale (Long-Term)

This phase prepares the app for growth and scalability. The focus is on optimizing storage, performance, and reliability — laying the groundwork for production deployment and handling a larger user base.

* [ ] Migrate media to Cloudinary or AWS S3
* [ ] Use Redis for caching likes/comments/feed
* [ ] Implement rate limiting and API analytics
* [ ] Convert monolith to microservices architecture
