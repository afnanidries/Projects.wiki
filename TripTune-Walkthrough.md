### 📄 **TripTune – App Walkthrough**

> *A personal project by Afnan Idries – AI-inspired playlist generator based on your road trip duration.*

---

## 🌟 Overview

**TripTune** is a web application that generates a Spotify playlist precisely tailored to the length of your trip. It blends your top tracks with a few fresh releases, delivering a seamless musical experience that ends as you arrive.

---

## 🎮 How It Works

1. **Enter Start & End Locations**  
   Calculates drive time using Google Maps Distance Matrix API.

2. **Log in via Spotify**  
   Authenticates securely using OAuth2 to access your top tracks.

3. **Click “Generate Playlist”**  
   Backend logic selects and arranges tracks to match trip duration.

4. **Get Your Custom Playlist**  
   Opens in Spotify, matched to your trip (±30s precision).

---

## 🖼️ Screenshots

> _Replace these placeholders with actual screenshots._

| Homepage | Playlist Result | Mobile View |
|----------|------------------|-------------|
| ![Homepage](../images/triptune-home.png) | ![Playlist](../images/triptune-result.png) | ![Mobile](../images/triptune-mobile.png) |

---

## 🔧 Technical Highlights

- **Trip Calculation** via Google Maps API
- **Spotify Integration**
  - OAuth2 Login
  - Fetches user’s top 30 tracks
  - Adds 1–2 new releases
  - Creates playlist via Spotify Web API
- **Session Token Refresh** built with Flask session logic
- **Timing Precision** within ±30 seconds of trip length

---

## 🧠 Design Notes

- Initially explored mood control and end-of-trip vibes using Spotify’s audio features API (now deprecated).
- Considered podcasts/audiobooks but Spotify limits non-music access by requiring exact IDs.
- Prioritized usability and speed with minimal frontend and mobile support.

---

## 🔗 Project Links

- **GitHub Repo:** [Projects/triptune](https://github.com/afnanidries/Projects/tree/main/triptune)  
- **Live Demo (when active):** [https://triptune.onrender.com](https://triptune.onrender.com)
