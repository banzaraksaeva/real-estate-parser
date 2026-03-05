# Real Estate Lead Parser

Automated lead generation system for real estate market — parses Telegram channels and VK groups to collect potential buyers and sellers.

## Stack
Python · Telethon · SQLite · Requests · python-dotenv

## Features
- Telegram parser: monitors 18+ real estate channels across Moscow, SPb and regions
- VK parser: searches posts via VK Analytics API
- Smart filtering: distinguishes owners from agents using keyword analysis
- Anti-spam: filters ads, courses, investment offers
- SQLite storage with deduplication
- Telegram bot admin interface
