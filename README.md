# SwasthyaSetu AI — Healthcare Access Prototype

A voice-friendly, multilingual healthcare-access navigation prototype.

## Run locally
```bash
docker build -t swasthyasetu-ai .
docker run --rm -p 8080:80 swasthyasetu-ai
```
Open http://localhost:8080

You can also open `index.html` directly in a modern browser.

## Current prototype features
- Bengali, English and Hindi language selection
- Browser speech recognition where supported
- Simple service-navigation checklist
- Emergency safety message
- No diagnosis, prescriptions, or medical triage
- No storage of user input

## Important limitations
This is a front-end demonstration. It does not connect to live hospital/facility directories, government schemes, emergency dispatch, or a generative AI API. Do not present those as working features. Before a public launch, integrate verified official data sources, add privacy/security controls, and have healthcare professionals review the content.

## Suggested next integrations
1. Official facility directory with source URL and last-verified date.
2. Voice transcription service with explicit consent.
3. Retrieval-based answers grounded only in verified public health information.
4. Accessibility testing with Bengali-speaking users.
