  # Ultra 4K Enhancer - Backend

This is a simple Node.js + Express backend to receive an image file from the frontend and forward it to an Upscale API (e.g., Upscale.media, Picsart or any provider).

## Files
- `index.js` - main server
- `package.json` - dependencies & start script
- `.gitignore` - ignore node_modules and .env

## Quick local run
1. Install dependencies:

```bash
npm install
```

2. Set your API key in environment variable (example):

```bash
export UPSCALE_API_KEY="your_api_key_here"
export UPSCALE_API_URL="https://api.upscale.media/upscale" # optional
```

3. Start server:

```bash
npm start
```

4. Test with curl (replace file path):

```bash
curl -X POST -F "image=@/path/to/photo.jpg" http://localhost:5000/api/upscale --output result.png
```

## Deploy to Render (free tier)
1. Create a GitHub repo and push these files.
2. Create a new Web Service on Render and connect your repo.
3. Set environment variables on Render: `UPSCALE_API_KEY` (and optionally `UPSCALE_API_URL`).
4. Deploy and use the provided URL in your frontend.

## Notes
- Adjust `API_URL` and form field names according to the provider's API docs.
- Keep API keys secret.
- For production/high-traffic, use cloud storage and CDN for images.
