## OSACE Hackathon Project

# Robot vs Human Image Classifier

A deep learning image classifier that distinguishes between robots and humans using CNN with transfer learning (MobileNetV2).

## Features

- 🤖 CNN-based classification with ~95% accuracy
- 🌐 Next.js frontend + Flask API backend
- 📊 Real-time statistics and prediction history
- 📤 Drag & drop image upload

## Quick Start

### Prerequisites

- Python 3.8+
- Node.js 18+

### 1. Install Dependencies

```bash
# Python dependencies
pip install -r requirements.txt

# Frontend dependencies
cd frontend
npm install
cd ..
```

### 2. Train Model (or use pre-trained)

```bash
python src/train.py --model_type transfer --epochs 10
```

### 3. Run the Application

**Terminal 1 - Backend API:**
```bash
python api/app.py
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

Open **http://localhost:3000** in your browser.

## Project Structure

```
├── src/           # Training & prediction scripts
├── api/           # Flask API server
├── frontend/      # Next.js web interface
├── models/        # Saved model files (.h5)
├── data/          # Training data (train/val/test)
└── database/      # SQLite predictions database
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/predict` | POST | Upload image for classification |
| `/history` | GET | Get prediction history |
| `/statistics` | GET | Get overall statistics |
| `/health` | GET | Health check |

## Troubleshooting

- **No module 'tensorflow'**: `pip install tensorflow`
- **Model not found**: Run `python src/train.py` first
- **Out of memory**: Use `--batch_size 16 --image_size 128`

## License

For educational purposes.
