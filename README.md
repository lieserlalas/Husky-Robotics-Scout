# Husky Robotics Scouting

A live scouting web app I built for my VEX V5 robotics team, 1744X (Husky Robotics).

**Live site:** https://huskyroboticscout.netlify.app

![Husky Robotics Scouting home screen](screenshot.png)

## Why I built it

Rankings only show where a team stands at the moment, not how well they would fit with us. I wanted real data to choose alliance partners who cover our weaknesses.

## What it does

- Tracks each team's autonomous points, driver and endgame scoring, play style (offense or defense) and notes
- Logs every match and calculates averages and totals for each team
- Shares live data through one link: I sign in with an owner passcode to add and edit data, and teammates view it in real time
- Exports backups and CSV files

## Impact

113 teams and 98 matches logged as of December 2026. The data helped our team form winning alliances at tournaments.

## Built with

HTML, CSS, JavaScript and Netlify (hosting, serverless functions and database). Built with help from AI coding tools.

This repository has the front end. The server function that saves the data runs on Netlify.

## Security

The owner passcode is never stored in this code. It is checked on the server, so viewers can only read the data.
