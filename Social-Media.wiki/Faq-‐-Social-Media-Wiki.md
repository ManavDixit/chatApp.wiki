# ❓ FAQ

Frequently Asked Questions about the MERN Social Media App.

---

### ❓ Why use the MERN Stack?

The MERN stack enables full JavaScript development across client, server, and database layers, allowing fast iteration and a unified development experience.

---

### ❓ How are media files stored?

Currently, media (images/videos) are stored locally using `Multer`. Future versions will support uploading to **Cloudinary** or **Amazon S3**.

---

### ❓ How does email verification work?

* Upon registration, a verification link is sent to the user's email
* The server uses hashed tokens (via `crypto`) to securely validate the link

---

### ❓ How is Google Login implemented?

The frontend uses Google OAuth to request a token, which is validated and exchanged for a JWT via a backend route.

---

### ❓ What deployment options are supported?

* Frontend: Vercel, Netlify, or Docker container
* Backend\:VPS
* Database: MongoDB Atlas

---

### ❓ Is this app mobile-friendly?

Yes, the frontend is responsive.&#x20;

---

### ❓ Can I contribute or extend this app?

Absolutely! Fork the repo, suggest improvements via pull requests, or raise issues for discussion.
