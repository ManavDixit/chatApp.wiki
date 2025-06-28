# 🔧 Features

This document outlines all key features currently implemented in the MERN Social Media App.

---

## 🔐 Authentication

* User registration with email verification
* Login via email/password or Google OAuth
* JWT-based session management

---

## 📝 Post System

* Create a post with:

  * Text
  * Image upload
  * Video upload (chunk-streamed)
* Like a post (toggle)
* Comment on a post
* Share post link

---

## 🧑‍🤝‍🧑 Social Features

* Profile page (with bio, profile pic)
* Follow/unfollow users
* View user’s own posts and liked posts
* Followers/following count

---

## 📺 Media Handling

* Upload images and videos using `Multer`
* Videos are streamed using HTTP range requests (efficient playback)
* Validations for file type and size

---

## 🔍 Explore & Discovery (Upcoming)

* Trending/public posts page
* Hashtag-based or keyword-based discovery

---

## 📬 Notifications (Planned)

* Real-time updates when someone likes/comments/follows you
* In-app notification center
* Email notifications (optional)

---

## 💬 Messaging (Planned)

* Real-time chat with Socket.IO
* Direct messages and group chat
* Message status indicators (typing, read)

---

## ⚙️ Admin (Planned)

* Basic admin dashboard
* Report management
* User moderation
