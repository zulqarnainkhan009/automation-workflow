# Weather API to Google Sheet

An n8n workflow that automatically logs weather data to Google Sheets every hour.

## How it works
1. Schedule Trigger runs the workflow every hour
2. HTTP Request fetches current weather from the Open-Meteo API
3. Edit Fields extracts temperature, humidity, wind speed and time
4. Google Sheets node appends a new row to the sheet

## Tools used
- n8n
- Open-Meteo API (free, no API key needed)
- Google Sheets

## Setup
1. Import `workflow.json` into n8n
2. Connect your Google Sheets account
3. Change the latitude and longitude in the HTTP Request node to your city
4. Activate the workflow
