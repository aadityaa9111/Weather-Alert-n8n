# Weather Prediction & Alert Automation (n8n)

## Overview
An automated workflow to fetch daily weather data from OpenWeather API, predict rain using a rule-based model, and send email alerts every morning.

## Tools Used
- n8n (workflow automation)
- OpenWeather API
- Email Notification

## Features
- Scheduled daily automation using Cron
- Live weather data fetching
- Rain / No Rain prediction based on humidity
- Email alerts

## Workflow Architecture
Cron → HTTP Request (Weather API) → Function Node (Prediction) → IF → Email Notification

## Status
Running locally
