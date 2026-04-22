# Weather CLI Python 🌤️

A simple, elegant Python CLI tool that fetches the current weather for any city in the world.

## 📋 Overview

This command-line application allows you to quickly check weather conditions from your terminal. Built with modern Python best practices, it demonstrates clean architecture and proper API integration.

## ✨ Features

- 🌍 Fetch weather data for any city worldwide
- 🎨 Clean and intuitive command-line interface
- 🔐 Secure API key management using environment variables
- 📊 Display temperature, conditions, humidity, and more
- ⚡ Fast and lightweight

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. Clone this repository:
```bash
git clone https://github.com/test-org-marthas-weather/weather-cli-python.git
cd weather-cli-python
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Set up your environment variables:
   - Create a `.env` file in the project root
   - Add your weather API key (e.g., from OpenWeatherMap):
   ```
   WEATHER_API_KEY=your_api_key_here
   ```

### Usage

Run the CLI tool with a city name:

```bash
python main.py --city "San Francisco"
```

Or simply run it and you'll be prompted for a city:

```bash
python main.py
```

## 🛠️ Built With

- **[requests](https://requests.readthedocs.io/)** - Elegant HTTP library for API calls
- **[Click](https://click.palletsprojects.com/)** - Beautiful command-line interface framework
- **[python-dotenv](https://github.com/theskumar/python-dotenv)** - Environment variable management

## 📚 Documentation

For detailed library documentation and implementation guides, see the [Reference Guide](docs/reference_guide.md).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Weather data provided by OpenWeatherMap API
- Built with love using Python and modern CLI best practices

---

**Note:** This is a learning project demonstrating Python CLI development, API integration, and software architecture principles.
