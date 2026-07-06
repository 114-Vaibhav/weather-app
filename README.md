# Weather Dashboard Application

A lightweight Angular weather dashboard that displays weather forecast data from a REST API.

## Project Description

This Angular application consumes a public Weather API to display weather forecast data in a clean, responsive table. The application is automatically deployed to GitHub Pages using GitHub Actions CI/CD pipeline.

### Features
- Displays weather forecast data including date, temperature (C/F), and summary
- Loading and error state handling
- Responsive design for desktop and mobile screens
- Automatic deployment via GitHub Actions
- Bonus features:
  - Total forecast count display
  - High temperature row highlighting (>30°C)
  - Refresh button to reload data

## Technology Stack

- **Angular Version**: 17.x
- **Node.js**: v18+
- **HTTP Client**: Angular HttpClient
- **CI/CD**: GitHub Actions
- **Hosting**: GitHub Pages

## Installation Steps

### Prerequisites
- Node.js (v18 or later)
- Angular CLI (`npm install -g @angular/cli`)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/weather-app.git
   cd weather-app