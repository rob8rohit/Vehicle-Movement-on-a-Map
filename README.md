# 🚗 Vehicle Movement on a Map

A frontend-only web application that **simulates a vehicle moving on a map** using dummy location data. The project visually demonstrates real-time movement of a vehicle along a predefined route.

---

## 🧠 Objective

Build a responsive web app that:

* Displays a map centered on a predefined route.
* Simulates real-time vehicle movement along that route.
* Draws the path (polyline) as the vehicle moves.
* Uses dummy JSON data to represent GPS coordinates.

---

## 🗺️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript (or any modern frontend framework such as React/Vue)
* **Map Library:** Google Maps JavaScript API / Leaflet / Mapbox GL JS
* **Hosting (Optional):** Netlify / Vercel / GitHub Pages / Render

---

## 📂 Project Structure

```
vehicle-map-simulator/
│
├── index.html              # Main entry file
├── style.css               # Styling for map and controls
├── script.js               # Core logic for map & movement simulation
├── dummy-route.json        # Static dummy data for route coordinates
└── README.md               # Project documentation
```

---

## 🧭 Features

✅ Displays an interactive map using your chosen library
✅ Vehicle marker moves along a predefined route
✅ Route path drawn dynamically using polylines
✅ Play / Pause controls for simulation
✅ Optional display of:

* Current coordinates
* Elapsed time or timestamp
* Speed (if timestamps are used)

---

## 🧩 Dummy Route Data

Create a local file named **`dummy-route.json`** containing a list of latitude and longitude points:

```json
[
  { "latitude": 17.385044, "longitude": 78.486671, "timestamp": "2024-07-20T10:00:00Z" },
  { "latitude": 17.385045, "longitude": 78.486672, "timestamp": "2024-07-20T10:00:05Z" },
  { "latitude": 17.385050, "longitude": 78.486680, "timestamp": "2024-07-20T10:00:10Z" }
]
```

This JSON is fetched and used to simulate vehicle movement in real-time.

---

## 🚀 Simulation Logic

1. Load map and route coordinates from `dummy-route.json`.
2. Initialize a vehicle marker at the first coordinate.
3. Update the vehicle position every few seconds using `setInterval()`.
4. Animate marker movement smoothly (optional).
5. Extend the polyline as the vehicle moves forward.

---

## 🎛️ Controls

* **▶ Play / ⏸ Pause:** Start or stop vehicle movement
* **🧭 Show Data:** Optionally display coordinate, time, or speed

---

## 📱 Responsiveness

* Designed to work seamlessly across desktop and mobile browsers.
* Ensure map container uses flexible CSS (`height: 100vh; width: 100%;`).

---

## 💡 Optional Enhancements

* Generate encoded polylines using:

  * [Google Polyline Utility](https://developers.google.com/maps/documentation/utilities/polylineutility)
  * [Valhalla Polyline Demo](https://valhalla.github.io/demos/polyline/)
* Use **Google Maps Directions API** or **Mapbox Directions API** to mock route data.
* Add multiple vehicles on the same map.

---

## 🧾 Evaluation Criteria

| Criteria                     | Description                                                |
| ---------------------------- | ---------------------------------------------------------- |
| **Code Structure & Quality** | Organized, modular, and readable code                      |
| **Functionality**            | Smooth and accurate vehicle movement simulation            |
| **UI/UX Design**             | Clean, responsive, and user-friendly                       |
| **Flexibility**              | Easily extendable with extra features or multiple vehicles |

---

## ☁️ Deployment

You can host your project using:

* **Netlify**
* **Vercel**
* **GitHub Pages**
* **Render**

Provide:
https://github.com/rob8rohit/Vehicle-Movement-on-a-Map.git
[RRohitResume (3).pdf](https://github.com/user-attachments/files/23053582/RRohitResume.3.pdf)
Contact - +91 7000313940

---

## 📞 Contact

For queries or clarifications:
📱 WhatsApp: **+91 83290 35311**

---

## 📹 Reference

Visual demo inspiration:
🔗 [YouTube – Vehicle Movement on Map Example](https://www.youtube.com/watch?v=0r0IMQvC1No)

