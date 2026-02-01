# Caching Proxy Server

A command-line interface (CLI) tool that starts a caching proxy server to forward requests to an origin server and cache responses for improved performance.

## Features

- **Request Forwarding**: Proxies requests to any specified origin server
- **Response Caching**: Caches responses to reduce load on the origin server
- **Cache Headers**: Adds custom headers to indicate cache hits/misses
- **Cache Management**: Clear cache on demand
- **Configurable Port**: Run the proxy on any available port

## Prerequisites

- Node.js (v14 or higher recommended)
- npm or yarn package manager

## Project URL: https://roadmap.sh/projects/caching-server

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <project-directory>
```

2. Install dependencies:
```bash
npm install
```

## Usage

### Starting the Proxy Server

To start the caching proxy server with a specific port and origin:

```bash
npm run caching-proxy -- --port <PORT> --origin <ORIGIN_URL>
```

**Example:**
```bash
npm run caching-proxy -- --port 3000 --origin https://dummyjson.com
```

This command will:
- Start the proxy server on port 3000
- Forward all requests to `https://dummyjson.com`
- Cache responses for subsequent requests

### Making Requests

Once the server is running, you can make requests to `http://localhost:<PORT>/<path>`:
*You need to run redis server from the settings menu otherwise redis will not work

```bash
# Example request
curl http://localhost:3000/products
```

The first request will:
1. Forward to `https://dummyjson.com/products`
2. Return the response with `X-Cache: MISS` header
3. Cache the response

Subsequent identical requests will:
1. Return the cached response with `X-Cache: HIT` header
2. Not hit the origin server

### Clearing the Cache

To clear all cached responses:

```bash
npm run caching-proxy -- --clear-cache
```

## Response Headers

The proxy adds a custom header to all responses:

- `X-Cache: HIT` - Response served from cache
- `X-Cache: MISS` - Response fetched from origin server

## Command-Line Options

| Option | Description | Required | Example |
|--------|-------------|----------|---------|
| `--port` | Port number for the proxy server | Yes* | `--port 3000` |
| `--origin` | Origin server URL to forward requests to | Yes* | `--origin https://dummyjson.com` |
| `--clear-cache` | Clear all cached responses | No | `--clear-cache` |

*Required when starting the server (not required when clearing cache)

## How It Works

1. **Request Reception**: The proxy server receives an HTTP request on the specified port
2. **Cache Check**: Checks if an identical request has been cached
3. **Cache Hit**: If cached, returns the stored response with `X-Cache: HIT` header
4. **Cache Miss**: If not cached, forwards the request to the origin server
5. **Response Caching**: Stores the origin server's response in cache
6. **Response Return**: Returns the response to the client with `X-Cache: MISS` header

## Example Workflow

```bash
# Terminal 1: Start the proxy server
npm run caching-proxy -- --port 3000 --origin https://dummyjson.com

# Terminal 2: Make requests
curl -i http://localhost:3000/products
# Response includes: X-Cache: MISS

curl -i http://localhost:3000/products
# Response includes: X-Cache: HIT (faster response)

# Clear cache
npm run caching-proxy -- --clear-cache

curl -i http://localhost:3000/products
# Response includes: X-Cache: MISS (cache was cleared)
```

## Development

The project uses `nodemon` for development, which automatically restarts the server when file changes are detected.

## Error Handling

The proxy server handles common error scenarios:
- Invalid origin URLs
- Network errors when connecting to origin
- Port already in use
- Invalid command-line arguments

## Performance Benefits

- **Reduced Latency**: Cached responses are served instantly
- **Lower Origin Load**: Fewer requests to the origin server
- **Bandwidth Savings**: Cached responses reduce network traffic
- **Improved Reliability**: Serves cached content even if origin is temporarily unavailable

## Author

Pulkit Dhirana
## Acknowledgments

This project was built as a solution for understanding caching mechanisms and proxy servers.
