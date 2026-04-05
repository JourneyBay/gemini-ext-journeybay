# JourneyBay — Gemini CLI Extension

AI Travel Planner for [Gemini CLI](https://geminicli.com). Plan trips, generate itineraries, discover places, and chat with a travel assistant.

## Install

```bash
gemini extensions install github:JourneyBay/gemini-ext-journeybay
```

## What it does

JourneyBay connects to your travel planning account and provides AI-powered tools directly in Gemini CLI:

- **Plan trips** — create trips with AI-generated day-by-day itineraries
- **Discover places** — search restaurants, museums, parks, and more
- **Import plans** — bring existing itineraries into JourneyBay
- **AI assistant** — chat with a travel expert for personalized advice

## Authentication

On first use, you'll be redirected to sign in with your JourneyBay account via OAuth. No API keys needed.

## Available Tools

| Tool | Description |
|------|-------------|
| `get_trips` | List your trips |
| `get_trip_details` | View full trip with itinerary |
| `create_trip` | Create a new trip |
| `generate_itinerary` | AI-generate a day-by-day plan |
| `adjust_itinerary` | Modify an existing itinerary |
| `import_itinerary` | Import from text or URL |
| `search_places` | Find places by location and filters |
| `get_place_details` | Detailed place information |
| `save_favorite` | Bookmark a place |
| `send_chat_message` | Chat with travel AI |

## Credits

AI operations (itinerary generation, chat, adjustments) consume JourneyBay credits. Check your balance at [journeybay.com](https://journeybay.com).

## Links

- [JourneyBay](https://journeybay.com)
- [Gemini CLI Extensions Gallery](https://geminicli.com/extensions/)

## License

MIT
