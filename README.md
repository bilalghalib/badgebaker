# BadgeBaker 🏅

**Bake metadata into badge images with ease**

BadgeBaker is a lightweight serverless function that embeds Open Badges metadata URLs into PNG badge images using the PNG tEXt chunk specification. Perfect for creating verifiable digital credentials that carry their own verification information.

---

## What It Does

BadgeBaker implements the [Open Badges specification](https://openbadges.org/) by "baking" credential URLs directly into PNG badge images. This allows badges to be self-contained: the image file itself contains the URL to verify its authenticity.

### The Problem It Solves

Traditional badge images are just pictures. If you share a badge, there's no way to verify:
- Who issued it
- What it represents
- If it's authentic
- When it was earned

**BadgeBaker solves this** by embedding verification URLs into the PNG file's metadata, following the Open Badges standard.

---

## How It Works

1. **Send a POST request** with a badge image (base64-encoded) and a verification URL
2. **BadgeBaker processes** the image by:
   - Extracting PNG chunks
   - Removing old "openbadges" metadata (if any)
   - Adding new metadata with your verification URL
   - Re-encoding the PNG
3. **Receive back** a PNG file with embedded metadata that validators can read

### Technical Details

- Uses PNG tEXt chunks with the keyword "openbadges"
- Inserts metadata after the PNG header chunk
- Maintains image quality (no re-compression)
- Idempotent (can process the same image multiple times safely)

---

## API Usage

### Endpoint

```
POST /api/bakeBadge
```

### Request Body

```json
{
  "base64Image": "iVBORw0KGgoAAAANSUhEUgAA...",
  "badgeUrl": "https://example.com/badges/assertion/12345"
}
```

### Response

Returns a PNG file as an attachment (`baked-badge.png`)

### Example with cURL

```bash
curl -X POST https://your-deployment.vercel.app/api/bakeBadge \
  -H "Content-Type: application/json" \
  -d '{
    "base64Image": "'"$(base64 -w 0 badge.png)"'",
    "badgeUrl": "https://example.com/badges/123"
  }' \
  --output baked-badge.png
```

### Example with JavaScript

```javascript
const fs = require('fs');
const axios = require('axios');

const imageBuffer = fs.readFileSync('badge.png');
const base64Image = imageBuffer.toString('base64');

axios.post('https://your-deployment.vercel.app/api/bakeBadge', {
  base64Image: base64Image,
  badgeUrl: 'https://example.com/badges/assertion/123'
}, {
  responseType: 'arraybuffer'
})
.then(response => {
  fs.writeFileSync('baked-badge.png', response.data);
  console.log('Badge baked successfully!');
});
```

### Test Endpoint

```bash
curl https://your-deployment.vercel.app/api/bakeBadge?test
# Returns: {"message":"Hello World!"}
```

---

## Deployment

### Deploy to Vercel (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Deploy**:
   ```bash
   vercel
   ```

3. **Your API will be available at**:
   ```
   https://your-project.vercel.app/api/bakeBadge
   ```

### Environment Requirements

- Node.js 14.x or later
- No environment variables required
- No database needed

---

## Local Development

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd badgebaker

# Install dependencies
npm install
```

### Running Locally

To test locally with Vercel CLI:

```bash
# Install Vercel CLI if you haven't
npm i -g vercel

# Run development server
vercel dev

# The API will be available at:
# http://localhost:3000/api/bakeBadge
```

### Testing

```bash
# Test the endpoint
curl http://localhost:3000/api/bakeBadge?test

# Process a badge locally
node -e "
const handler = require('./api/bakeBadge');
const fs = require('fs');

const mockReq = {
  body: {
    base64Image: fs.readFileSync('input.png').toString('base64'),
    badgeUrl: 'https://example.com/badge/123'
  },
  query: {}
};

const mockRes = {
  json: (data) => console.log(data),
  send: (data) => fs.writeFileSync('output.png', data),
  setHeader: () => {},
  status: (code) => ({ send: (msg) => console.error(code, msg) })
};

handler(mockReq, mockRes);
"
```

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `pngjs` | ^7.0.0 | PNG image processing |
| `png-chunks-extract` | ^1.0.0 | Extract PNG chunks |
| `png-chunks-encode` | ^1.0.0 | Encode PNG chunks |
| `png-chunk-text` | ^1.0.0 | Handle tEXt chunks |
| `crc` | ^4.3.2 | CRC checksums |

---

## Open Badges Standard

This project implements the [Open Badges 1.0 Baking Specification](https://github.com/mozilla/openbadges-specification/blob/master/Baking/index.md).

### What is Open Badges?

Open Badges is a standard for digital credentials that allows you to:
- Issue verifiable achievements
- Store rich metadata about skills and accomplishments
- Share badges across platforms
- Verify authenticity cryptographically

### How Baking Works

"Baking" is the process of embedding assertion URLs into the badge image:

1. The badge image (PNG) is composed of chunks
2. A tEXt chunk with keyword "openbadges" is added
3. The value is the URL to the badge assertion (JSON metadata)
4. Validators can extract this URL and verify the badge

---

## Project Structure

```
badgebaker/
├── api/
│   └── bakeBadge.js       # Main serverless function
├── package.json           # Dependencies and metadata
├── package-lock.json      # Locked dependency versions
├── input.png              # Example input image
├── output.png             # Example output image
├── README.md              # This file
├── claude.md              # Detailed code review and analysis
└── LICENSE                # GPL v3 license
```

---

## Use Cases

- **Educational Institutions**: Issue verifiable course completion badges
- **Professional Certifications**: Create tamper-proof certification badges
- **Event Attendance**: Proof of participation in conferences/workshops
- **Employee Recognition**: Internal achievement badges
- **Online Learning Platforms**: Skill achievement badges
- **Open Source Contributions**: Contributor recognition badges

---

## Limitations

- Only supports PNG format (not SVG, JPG, or other formats)
- No input validation (accepts any base64 data)
- No authentication (publicly accessible)
- No rate limiting (can be abused)
- Basic error handling (generic error messages)
- No batch processing (one badge at a time)

See [claude.md](./claude.md) for a complete analysis of pros, cons, and future evolution ideas.

---

## Security Considerations

**Note**: This is a basic implementation. For production use, consider adding:

- Input validation (verify PNG format, URL validity, size limits)
- Rate limiting (prevent abuse)
- Authentication/API keys
- CORS configuration
- Error logging and monitoring
- Request size limits

---

## Contributing

Contributions are welcome! Areas for improvement:

- [ ] Add input validation
- [ ] Implement proper error handling
- [ ] Add unit tests
- [ ] Support batch processing
- [ ] Add badge verification endpoint
- [ ] Support Open Badges 2.0/3.0
- [ ] Add SVG support
- [ ] Create API documentation (OpenAPI/Swagger)

---

## License

This project is licensed under the ISC License.

---

## Resources

- [Open Badges Specification](https://openbadges.org/)
- [PNG Specification](http://www.libpng.org/pub/png/spec/)
- [Vercel Serverless Functions](https://vercel.com/docs/concepts/functions/serverless-functions)
- [Mozilla Open Badges](https://github.com/mozilla/openbadges-specification)

---

## Support

For detailed code analysis, see [claude.md](./claude.md).

For issues and questions, please open an issue on the repository.

---

**Made with ❤️ for the Open Badges community**
