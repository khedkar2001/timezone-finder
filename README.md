🌍 Timezone Finder Project

📌 Overview

This project retrieves timezone information based on:

The user’s current location (using the HTML5 Geolocation API).

An address entered by the user (using Geoapify Geocoding + Timezone APIs).

The app is built as a simple web page where users can:

View their current timezone automatically.

Enter an address to get the corresponding timezone.

🎯 Features

✅ Detects user’s location with Geolocation API

✅ Fetches timezone based on latitude & longitude via Geoapify Timezone API

✅ Converts an address to coordinates using Geoapify Geocoding API

✅ Displays the timezone for entered address

✅ Error handling with clear messages (invalid address, denied geolocation, API errors)

🖥️ User Interface

The web page includes:

A display area for the user’s current timezone

An input field for entering an address

A button to fetch timezone by address

A result section to display the retrieved timezone

👉 Figma Design Link:-  https://www.figma.com/file/CSwRxPkdiFzE0H9hqbZiOm/Untitled?node-id=0%3A1&t=PGLrcIv4Ch80kUit-1


🔒 Error Handling

❌ Geolocation denied → Show: "Unable to access location. Please allow location access."

❌ Invalid address → Show: "Address not found. Try again."

❌ API error → Show: "Something went wrong. Please try later."

📌 Tech Stack

HTML5

CSS3

JavaScript (Fetch API)

Geoapify APIs (Geocoding + Timezone)
