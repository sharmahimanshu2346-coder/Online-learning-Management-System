# LPU Learn — Online Learning Management System

A client-side Online Learning Management System built for Lovely Professional University learners, featuring course browsing, one-click enrollment, lesson-by-lesson progress tracking, ratings and feedback, notifications, and an admin dashboard.

## Demo Video
<!-- Option A: Drag and drop your .mp4 file into GitHub's README editor to generate a playable video link, or paste the link below -->
[Watch Project Demo Video](your-video-link-here)

<!-- Option B: YouTube thumbnail link -->
<!-- [![Watch the Demo](https://img.youtube.com/vi/YOUR_VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=YOUR_VIDEO_ID) -->

<!-- Option C: Google Drive link -->
<!-- [Watch on Google Drive](https://drive.google.com/your-shareable-link) -->

## Key Features
* **Course Catalog & Search:** Search courses by title or instructor and filter by category across pre-loaded starter courses (*Web Development Basics*, *Mathematics for Engineers*, *Python for Beginners*, *Arduino Starter Kit*, *Communication Skills*, and *Environmental Studies*).
* **Student Accounts & Profile:** Register or log in with persistent session state, and update profile details including full name, registration number, branch/section, and bio.
* **Enrollment & Lesson Progress:** Enroll in courses, check off completed lessons, track live completion percentages with a progress bar, and receive completion notifications.
* **Course Ratings & Feedback:** Enrolled learners can rate courses (1–5 stars) and post reviews that update average course ratings.
* **Notifications Center:** Tracks welcome messages, enrollment confirmations, course completions, and new course announcements with an unread badge counter and "Mark all as read" action.
* **Admin Dashboard:** View platform statistics (students, courses, enrollments, feedback posts), add new courses with custom lesson lists, delete courses, and manage registered users.
* **Zero-Backend Persistence:** All application data is stored locally in the browser using `localStorage`, making it ready for static hosting like GitHub Pages or Netlify.

## Tech Stack
* **Frontend:** HTML5, CSS3 (custom CSS variables, responsive mobile layout), Vanilla JavaScript
* **Storage:** Browser `localStorage` (`lms_*` keys)
* **Hosting:** GitHub Pages / Netlify

## Demo Credentials & Notes
* **Demo Admin Account:** `admin@lpu.in` / `admin123`
* **Student Access:** Create a new student account directly from the **Login / Register** tab.
* *Note:* Because this is a client-side academic prototype using `localStorage`, passwords are stored in browser storage for demonstration purposes rather than a backend authentication server.

## How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/lpu-learn.git](https://github.com/your-username/lpu-learn.git)
