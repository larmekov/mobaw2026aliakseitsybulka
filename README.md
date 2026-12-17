# NASA Anomaly Monitor

A cross-platform mobile application developed with React Native, Expo and TypeScript as part of a university mobile development project.

The app combines locally created anomaly reports with data from NASA's Astronomy Picture of the Day (APOD) API.

## Features

- Home screen with NASA APOD data
- Search NASA APOD records by date range
- Create custom anomaly reports
- Select images from the device gallery
- Store and display user-created anomalies
- Detail views using Expo Router
- Sorting and pagination
- Shared application state with React Context

## Tech Stack

- React Native
- Expo
- TypeScript
- Expo Router
- React Context
- NASA APOD API

## Setup

cd myApp
npm install

Create a .env file inside myApp with:

EXPO_PUBLIC_NASA_API_KEY=your_nasa_api_key_here

Then start:

npx expo start

## University Project

Developed as part of coursework at Munich University of Applied Sciences.

The project focuses on mobile application development with React Native and Expo, including navigation, forms, image handling, external API integration and shared application state.
