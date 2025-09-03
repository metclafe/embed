# Player Embed System

A simple and reliable system for embedding video players with automatic server fallback.

## How to Use

### 1. Basic Implementation

Add the script to your HTML page:
```html
<script src="https://cdn.jsdelivr.net/gh/metclafe/embedjs@main/embed.js"></script>
```

Add the player div where you want the video to appear:
```html
<div playerembed="channel-name"></div>
```

### 2. Server Configuration

The system uses a JSON file to manage server domains. Create a `list.json` file:
```json
{
    "domains": [
        "https://server1.domain.com/embed/",
        "https://server2.domain.com/embed/",
        "https://server3.domain.com/embed/"
    ]
}
```

### 3. Features

- Automatic server fallback
- Smart server availability checking
- Loading state indication
- Error handling with user-friendly messages
- Fullscreen support
- Responsive design (100% width)

### 4. Example

Complete example of implementation:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Player Example</title>
</head>
<body>
    <!-- Player will appear here -->
    <div playerembed="channel-name"></div>

    <!-- Add the script -->
    <script src="https://cdn.jsdelivr.net/gh/metclafe/embedjs@main/embed.js"></script>
</body>
</html>
```

### 5. Parameters

The `playerembed` attribute accepts the following format:
- `channel-name`: Your channel or video identifier

### 6. Error Messages

The system will display user-friendly messages in the following cases:
- When checking servers: "Checking available servers..."
- When no servers are available: "No servers available at the moment. Please try again later."
- When there's an error loading the server list: "Error loading server list. Please try again later."

## License

MIT License
