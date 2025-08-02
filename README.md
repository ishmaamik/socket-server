# Protilipi Socket Server

## Overview
This is a WebSocket server for the Protilipi collaboration platform, handling real-time collaborative editing and room management.

## Prerequisites
- Node.js (v14 or later)
- npm

## Installation
1. Clone the repository
2. Navigate to the socket-server directory
3. Run `npm install`

## Configuration
- The server uses port 3001 by default
- You can override the port by setting the `PORT` environment variable

## Running the Server
- Development mode: `npm run dev`
- Production mode: `npm start`

## Deployment
- Can be deployed on any Node.js hosting platform (Heroku, DigitalOcean, etc.)
- Ensure environment variables are set correctly

## WebSocket Events
- `join`: User joins a room
- `content`: Content update broadcast
- `userCount`: Tracks number of users in a room

## Logging
Detailed logs are printed to the console for debugging and monitoring. 