# SurgiScan

Checks that the right tools are on a crash cart or surgical table. You name the procedure, point a camera at the tools, and it lists what's there and what's missing.

Built at TerraHacks 2025 by Daniel Ganjali and Arjan Waraich.

## How it works

1. An agent looks up the tools a procedure needs from medical literature and the web. If that fails, it uses built-in lists for common emergencies.
2. YOLOv8 finds the objects in each camera frame.
3. CLIP names each object.
4. The API compares the two lists and returns what's missing.

We fine-tuned CLIP on 15 surgical tools, including scalpels, retractors, clamps and forceps. The trained weights aren't in this repo. Without them, the backend uses the standard CLIP model with a more general tool list. To train your own, see [`CLIP/CLIP_README.md`](CLIP/CLIP_README.md).

## Run it

Start the API on http://localhost:8000, with docs at `/docs`:

```bash
cd backend
./start.sh
```

In another terminal, start the demo viewer on http://localhost:3000. It plays a processed sample video next to the tool images, and isn't connected to the API.

```bash
cd frontend
npm install
npm run dev
```

The lookup agent uses OpenAI, so set `OPENAI_API_KEY` if you want it.

## API

| Endpoint | What it does |
|---|---|
| `POST /input-procedure` | Start a session and get the tool checklist |
| `POST /realtime-validate` | Check one camera frame |
| `POST /upload-images` | Upload photos of the cart |
| `POST /validate-inventory` | Compare everything found with the checklist |
| `GET /session/{session_id}` | Get a session |
| `GET /logs` | Past checks |

`GET /crops-analysis` returns made-up sample data for the demo.

## Other folders

- `MCP-scraping/`: the lookup agent, plus a Streamlit version of the app
- `demo-backend/`, `demo-frontend/`: earlier demo versions

This is a hackathon prototype. Don't use it for real medical decisions.

## License

[MIT](LICENSE)
