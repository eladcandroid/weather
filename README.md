# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather information using the National Weather Service (NWS) API. This server enables AI assistants to access current weather alerts and forecasts for locations within the United States.

## Features

- 🌦️ **Weather Forecasts**: Get detailed weather forecasts for any US location using latitude/longitude coordinates
- ⚠️ **Weather Alerts**: Retrieve active weather alerts and warnings for any US state
- 🇺🇸 **NWS Integration**: Built on the reliable National Weather Service API
- 🔌 **MCP Compatible**: Works with any MCP-compatible AI assistant or client

## Installation

### Prerequisites

- Node.js 16+ 
- npm or yarn

### Setup

1. Clone the repository:
```bash
git clone https://github.com/eladcandroid/weather.git
cd weather
```

2. Install dependencies:
```bash
npm install
```

3. Build the project:
```bash
npm run build
```

## Usage

This MCP server can be used with any MCP-compatible client. The server runs via stdio transport.

### Running the Server

```bash
npm run build && node build/index.js
```

Or if installed globally:
```bash
weather
```

### Available Tools

#### `get_forecast`
Get a detailed weather forecast for a specific location.

**Parameters:**
- `latitude` (number): Latitude of the location (-90 to 90)
- `longitude` (number): Longitude of the location (-180 to 180)

**Example:**
```json
{
  "tool": "get_forecast",
  "arguments": {
    "latitude": 40.7128,
    "longitude": -74.0060
  }
}
```

#### `get_alerts`
Get active weather alerts for a US state.

**Parameters:**
- `state` (string): Two-letter state code (e.g., "CA", "NY", "TX")

**Example:**
```json
{
  "tool": "get_alerts",
  "arguments": {
    "state": "CA"
  }
}
```

## API Information

This server uses the [National Weather Service API](https://www.weather.gov/documentation/services-web-api), which:

- ✅ Is free to use
- ✅ Requires no API key
- ✅ Provides high-quality weather data
- ❌ Only covers US locations
- ❌ Requires proper User-Agent headers

## Development

### Project Structure

```
weather/
├── src/
│   └── index.ts          # Main server implementation
├── build/                # Compiled JavaScript (generated)
├── package.json          # Project configuration
├── tsconfig.json         # TypeScript configuration
└── README.md            # This file
```

### Technologies Used

- **TypeScript**: Type-safe development
- **Model Context Protocol SDK**: MCP server implementation
- **Zod**: Input validation and schema definition
- **National Weather Service API**: Weather data source

### Building

```bash
npm run build
```

### Development Scripts

- `npm run build`: Compile TypeScript to JavaScript
- `npm test`: Run tests (currently not implemented)

## Configuration

The server uses the following configuration:

- **API Base URL**: `https://api.weather.gov`
- **User Agent**: `weather-app/1.0`
- **Transport**: Standard I/O (stdio)

## Limitations

- Only supports US locations (limitation of NWS API)
- Requires internet connection to fetch weather data
- Rate limiting may apply based on NWS API usage policies

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

ISC License - see package.json for details.

## Support

For issues and questions:
- Open an issue on GitHub
- Check the [National Weather Service API documentation](https://www.weather.gov/documentation/services-web-api)
- Review [MCP documentation](https://modelcontextprotocol.io/docs) for client setup

---

Built with ❤️ using the Model Context Protocol
