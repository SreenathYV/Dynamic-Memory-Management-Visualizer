# OS Project - Memory Management Visualizer

A full-featured Operating Systems visualization project that demonstrates three core memory management concepts in one interactive web app:

- Paging (FIFO and LRU page replacement)
- Segmentation (First Fit and Best Fit allocation)
- Virtual Memory (Page table, TLB, disk/ram state, and page faults)

The frontend is a modern single-page UI, and the backend is a Flask API that powers paging simulations.

## Highlights

- Real-time step-by-step frame visualization for paging
- API-driven comparison between FIFO and LRU
- Segmentation table, memory map, and logical-to-physical address translation
- Virtual memory simulation with TLB cache and access log
- Externalized frontend assets:
  - index.html
  - styles.css
  - script.js
- Flask serves both API and frontend routes

## Tech Stack

- Backend: Python, Flask, Flask-CORS
- Frontend: HTML, CSS, JavaScript, Chart.js
- Runtime: Conda environment (ai)

## Project Structure

- app.py: Flask backend and paging algorithms (FIFO/LRU)
- index.html: Main application UI layout
- styles.css: Styling and visual theme
- script.js: Frontend logic for all three modules
- settings.json: Local editor/environment settings

## Modules and Logic

### 1. Paging

Inputs:

- Page reference string
- Number of frames
- Algorithm (FIFO or LRU)

Backend endpoints:

- POST /fifo
- POST /lru

Output:

- Step-by-step frame states
- Hit/fault status per step
- Total hits, total faults, and hit ratio

### 2. Segmentation

Implemented in frontend JavaScript.

Features:

- Add/remove named segments
- First Fit and Best Fit allocation
- Segment table with base and limit
- Memory map showing allocated and free blocks
- Address translation with fault handling

### 3. Virtual Memory

Implemented in frontend JavaScript.

Features:

- Configurable virtual pages, physical frames, page size
- FIFO/LRU replacement
- TLB simulation (limited cache)
- Page table and disk/ram visualization
- Access log for hit/fault events

## Setup and Run

### Prerequisites

- Python 3.x
- Conda environment named ai with Flask dependencies installed

Install dependencies inside ai (if needed):

```powershell
conda activate ai
pip install flask flask-cors
```

Run the app:

```powershell
conda activate ai
python app.py
```

The app runs on:

- http://127.0.0.1:5000

The browser auto-opens when the server starts.

## API Reference

### POST /fifo

Request body:

```json
{
  "pages": [1, 2, 3, 1, 4, 5],
  "capacity": 3
}
```

Response shape:

```json
{
  "steps": [
    {
      "page": 1,
      "frames": [1],
      "hit": false
    }
  ],
  "faults": 5
}
```

### POST /lru

Same request/response structure as /fifo with LRU policy.

## Verified Behavior

- GET / returns the frontend (index.html)
- GET /styles.css returns stylesheet
- GET /script.js returns frontend logic
- POST /fifo returns valid simulation response
- POST /lru returns valid simulation response
- Frontend IDs and script bindings are consistent

## Troubleshooting

If the page opens but simulation does not run:

- Ensure Flask server is active
- Ensure app is started from project folder
- Ensure ai environment has Flask and Flask-CORS

If port 5000 is already in use:

- Stop existing process using that port, then restart app

## Future Improvements

- Add Optimal page replacement algorithm
- Add export/import for simulation scenarios
- Add unit tests for FIFO/LRU logic
- Add dark/light theme switch and accessibility options

## License

This project is for educational use in Operating Systems learning and demonstrations.
