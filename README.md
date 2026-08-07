# Travelloop

Travelloop is a Flask-based travel planning backend for the Travelloop hackathon project. It provides authentication, trip management, AI-generated itineraries, and weather data endpoints.

## Features
- User registration and login
- JWT-based authentication
- Trip and stop management
- AI-generated trip and packing suggestions
- Weather lookup endpoints

## Project Structure
- app.py — Flask application entry point
- auth.py — authentication helpers and database access helpers
- db.py — SQLite schema initialization and seed data
- routes/ — API route blueprints
- templates/ — frontend templates
- index1.html — SPA entry point

## Setup
1. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Create a local environment file
   ```bash
   copy .env.example .env
   ```
4. Run the app
   ```bash
   python app.py
   ```

## Environment Variables
- SECRET_KEY
- OPENROUTER_API_KEY
- OPENROUTER_MODEL
- OWM_API_KEY

## API Health Check
```bash
curl http://localhost:5000/api/health
```
