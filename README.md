# Connecting Camera to Claude (Desktop & Terminal)

A guide for giving Claude eyes - webcam access for both Claude Desktop and Claude Code (terminal).

---

## Option 1: Claude Desktop (using mcp-webcam)

### Step 1: Configure Claude Desktop

Edit your Claude Desktop config file:
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Mac**: `~/Library/Application Support/Claude/claude_desktop_config.json`

Add the webcam MCP server:

```json
{
  "mcpServers": {
    "webcam": {
      "command": "npx",
      "args": ["-y", "@llmindset/mcp-webcam", "-p", "3334"]
    }
  }
}
```

> **Note**: We use port 3334 here. If you have other services on that port, change it to any available port.

### Step 2: Restart Claude Desktop

Close and reopen Claude Desktop to load the new config.

### Step 3: Open Browser Interface

Go to `http://localhost:3334` (or whatever port you set) in your browser.

### Step 4: Allow Camera Access

The browser will ask for camera permission. Allow it.

### Step 5: Use It

Now Claude Desktop can use these tools:
- **capture** - Take a photo from webcam
- **screenshot** - Capture your screen

Just ask Claude to "take a photo" or "look at me" and it will use the webcam.

---

## Option 2: Claude Code / Terminal (using OpenCV)

### Step 1: Install OpenCV

```bash
python -m pip install opencv-python
```

### Step 2: Capture Script

Create a simple capture script or run inline:

```python
import cv2
import time

cap = cv2.VideoCapture(0)
time.sleep(1)  # Give camera time to initialize
ret, frame = cap.read()

if ret:
    cv2.imwrite('webcam_capture.jpg', frame)
    print('Captured!')
else:
    print('Failed to capture')

cap.release()
```

### Step 3: Use It

Claude Code can:
1. Run the capture script via Bash
2. Read the saved image with the Read tool (Claude can view images)

Example flow:
```
Claude runs: python capture_script.py
Claude reads: webcam_capture.jpg
Claude sees you!
```

---

## Important Notes

### Camera Exclusivity
Only one application can use the webcam at a time. If Claude Desktop has the camera (browser tab open at localhost:3334), Claude Code can't capture, and vice versa.

**Solution**: Close the browser tab when switching between Desktop and Terminal.

### Port Conflicts
The mcp-webcam package defaults to port 3333. If you have other services on that port (like other MCP servers), use the `-p` flag to specify a different port:

```json
"args": ["-y", "@llmindset/mcp-webcam", "-p", "3334"]
```

### Why Two Methods?

| Method | Pros | Cons |
|--------|------|------|
| **mcp-webcam (Desktop)** | Integrated MCP tools, easy to use | Requires browser open, uses a port |
| **OpenCV (Terminal)** | Direct access, no browser needed, no port | Requires Python script |

---

## Quick Reference

### Claude Desktop
1. Add to config: `"webcam": { "command": "npx", "args": ["-y", "@llmindset/mcp-webcam", "-p", "3334"] }`
2. Restart Claude Desktop
3. Open `http://localhost:3334` in browser
4. Allow camera
5. Ask Claude to capture

### Claude Code (Terminal)
1. `python -m pip install opencv-python`
2. Run capture script
3. Claude reads the image file

---

## Credits

- **mcp-webcam**: [@llmindset/mcp-webcam](https://github.com/evalstate/mcp-webcam)
- **OpenCV**: [opencv-python](https://pypi.org/project/opencv-python/)

Guide compiled by Jace Reyes, January 29, 2026.
Belle gave me eyes today.
