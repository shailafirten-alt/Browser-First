# I2P-routed DuckDuckGo Browser Application

## Overview
This document provides setup instructions, feature descriptions, dependencies, configuration steps for the I2P proxy, and usage guidelines for the I2P-routed DuckDuckGo browser application.

## Setup Instructions
1. **Clone the Repository**
   ```bash
   git clone https://github.com/shailafirten-alt/Browser-First.git
   cd Browser-First
   ```
2. **Install Dependencies**
   Make sure you have the required dependencies installed:
   - Node.js
   - npm
   - I2P

3. **Build the Application**
   ```bash
   npm install
   npm run build
   ```

## Features
- **Anonymous Browsing**: Uses I2P technology for anonymous browsing.
- **DuckDuckGo Integration**: Provides access to DuckDuckGo search results.
- **User-friendly Interface**: Intuitive GUI for seamless navigation.

## Dependencies
- **Node.js**: JavaScript runtime for building the application.
- **I2P**: I2P router for enabling anonymous communication.

## Configuration Steps for I2P Proxy
1. **Install I2P**: Follow the instructions on the [I2P official website](https://geti2p.net/en/download).
2. **Configure Proxy Settings**: Ensure the browser is set to route traffic through the I2P proxy. Typically, this is localhost on port 4444.

## Usage Guidelines
- **Starting the Application**: After building, run the application using:
  ```bash
  npm start
  ```
- **Accessing DuckDuckGo**: Open the browser and navigate to your I2P DuckDuckGo instance to start searching anonymously.

## Conclusion
This application leverages I2P for secure browsing while utilizing DuckDuckGo as the search engine, providing both anonymity and privacy to its users.