# 🎥 YouTube-Style Video Listing App

A React-based video listing application that fetches and displays video data from the FreeAPI Videos API in a clean YouTube-inspired interface.

The project focuses on:

* API integration in React
* Responsive video card layouts
* Dynamic UI rendering
* Component-based frontend architecture

---

## 🚀 Features

* ✅ Fetch videos dynamically from API
* ✅ Display videos in responsive card layout
* ✅ Show video thumbnail, title, and channel details
* ✅ YouTube-style browsing interface
* ✅ Loading and error state handling
* ✅ Built using React functional components and hooks

---

## ⚙️ Tech Stack

### Frontend

* React
* JavaScript
* CSS / Tailwind CSS

### API

* FreeAPI YouTube Videos API

API Endpoint:

```id="5kp7i4"
https://api.freeapi.app/api/v1/public/youtube/videos
```

---

## 🏗️ Project Structure

```id="l2tq9n"
.
├── public/
├── src/
│   ├── components/
│   │   └── VideoCard.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
├── vite.config.js
└── README.md
```

---

## ⚡ Getting Started

### 1. Clone the repository

```bash id="y2svy5"
git clone https://github.com/your-username/youtube-video-listing-app.git
cd youtube-video-listing-app
```

---

### 2. Install dependencies

```bash id="65lsjn"
npm install
```

---

### 3. Start development server

```bash id="0vr9uk"
npm run dev
```

---

### 4. Open in browser

```id="kj6khm"
http://localhost:5173
```

---

## 📡 API Integration

The application fetches video data using:

```js id="bh25jt"
const response = await fetch(
  "https://api.freeapi.app/api/v1/public/youtube/videos"
);
```

---

## 🧠 Core Concepts Used

### React Hooks

* `useState`
* `useEffect`

### Async Programming

* Fetch API
* Async/Await

### UI Rendering

* Dynamic list rendering
* Reusable components
* Conditional rendering

---

## 🖼️ Application Flow

1. User opens application
2. App fetches videos from API
3. Videos are rendered as cards
4. User browses videos in a YouTube-style interface

---

## 🎨 UI Design

The interface is inspired by YouTube’s browsing layout and focuses on:

* Clear video visibility
* Responsive grid structure
* Thumbnail-first design
* Clean typography and spacing

Each video card may include:

* Video thumbnail
* Video title
* Channel name
* Views count
* Published date

---

## 🛡️ Error Handling

The application handles:

* API request failures
* Invalid API responses
* Network issues
* Loading states

Example:

```js id="p65s7z"
try {
  const response = await fetch(API_URL);
  const data = await response.json();
  setVideos(data.data);
} catch (error) {
  console.error(error);
}
```

---

## 🧪 Example Component Structure

```jsx id="63by2e"
function VideoCard({ video }) {
  return (
    <div className="video-card">
      <img src={video.thumbnail} alt={video.title} />
      <h2>{video.title}</h2>
      <p>{video.channelName}</p>
    </div>
  );
}
```

---

## 🚀 Future Improvements

* 🔍 Search videos functionality
* ▶️ Video detail/watch page
* ❤️ Save videos / favorites
* 📱 Better mobile responsiveness
* 🌙 Dark mode support
* 📊 Category filtering
* ⏳ Infinite scrolling / pagination

---

## 📊 Possible UI Enhancements

* Skeleton loading cards
* Hover animations
* Responsive masonry grid
* Sidebar navigation
* Tailwind UI improvements

---

## 📜 License

MIT License

---

## 👨‍💻 Author

Built as a React practice project to improve:

* API integration
* State management
* Component-based architecture
* Responsive frontend UI development

---

## ⭐ Learning Outcomes

By building this project, you learn:

* Working with REST APIs in React
* Rendering dynamic video content
* Building reusable UI components
* Designing responsive layouts
* Structuring scalable React applications
