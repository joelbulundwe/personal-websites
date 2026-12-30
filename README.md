# Personal websites

The code for my three websites. They are plain HTML and CSS, served by Nginx on a server I run myself.

| Folder | Site | What it is |
|---|---|---|
| `com` | https://joelbulundwe.com | Home page and resume |
| `tech` | https://joelbulundwe.tech | Homelab projects, write-ups and the Jacob AI chat page |
| `labs` | https://labs.joelbulundwe.tech | Lab portal |
| `nginx` | | The caching and security header settings |

## How it is built

- **No framework.** Each page is one HTML file, so there is nothing to build and very little to break.
- **One shared look.** All three sites use the same `theme.css`: a green side panel that becomes a top bar on phones.
- **Self-hosted font.** Figtree is served from my own server, not from a font service.
- **Accessible basics.** Skip links, visible focus outlines, labeled controls and reduced-motion support.
- **Safe chat output.** The chat page adds replies as text, never as HTML.

## Run it locally

```
cd tech
python3 -m http.server 8000
```

Then open http://localhost:8000. The chat page needs its own API, so set `API` in `tech/ai/jacobAI/index.html` first.

The API behind the chatbot is in https://github.com/joelbulundwe/jacob-ai.

## Left out on purpose

The resume PDF, the analytics code, the chatbot's real API address and my server configuration are not in this repository.

## Credits

Font: Figtree, used under the SIL Open Font License. See `third-party/figtree/OFL.txt`. That license covers the font only.
