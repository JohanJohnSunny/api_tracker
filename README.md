# Weather Tracker

A lightweight Python command-line application that fetches and displays real-time weather data for any city using the [OpenWeatherMap API](https://openweathermap.org/api).

## Features

- **Real-Time Weather Lookup**: Fetches live weather details for any city worldwide in metric units (°C).
- **Secure API Key Management**: Loads your API key safely from a local `.env` file using `python-dotenv`.
- **Clean Terminal Output**: Formats and prints the server's JSON response in an easy-to-read key-value layout.
- **Built-In Error Handling**: Gracefully handles missing API keys, invalid city names (`404`), unauthorized keys (`401`), connection timeouts, and network errors.

## Prerequisites

- [Python 3.7+](https://www.python.org/downloads/)
- `pip` (Python package installer)
- A free API key from [OpenWeatherMap](https://home.openweathermap.org/users/sign_up)

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Install dependencies

Install the required Python packages:

```bash
pip install requests python-dotenv
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project and add your OpenWeatherMap API key:

```env
WEATHER_API_KEY=your_openweathermap_api_key_here
```

> **Note:** Never commit your `.env` file to version control. It is already listed in `.gitignore`.

### 4. Run the application

```bash
python tracker.py
```

When prompted, enter the name of a city:

```text
Enter a city: London
```

## Example Output

```text
Enter a city: London
Sending request to the server for city London
Server response code 200

 DATA RECEIVED FROM SERVER 

--------------------------------------------------
 coord        :{'lon': -0.1257, 'lat': 51.5085}
 weather      :[{'id': 803, 'main': 'Clouds', 'description': 'broken clouds', 'icon': '04d'}]
 main         :{'temp': 15.2, 'feels_like': 14.8, ...}
 name         :London
 ...
--------------------------------------------------
```

## Project Structure

```text
weather-tracker/
├── tracker.py      # Main CLI script to fetch and display weather data
├── .env            # Local environment variables (gitignored)
└── .gitignore      # Excludes .env and Python cache files
```