Innomatics AI Recruiter
An intelligent AI-powered recruitment assistant that automates resume screening and candidate-job matching.
🚀 Getting Started
Installation
bash
Copy
# Install dependencies
pip install -r requirements.txt
Running the Application
bash
Copy
# Run backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Run frontend (in new terminal)
streamlit run streamlit_app.py
📁 Project Structure
plain
Copy
innomatics-ai-recruiter/
├── app/
│   ├── main.py          # FastAPI backend
│   ├── database.py      # Database configuration
│   └── models.py        # SQLAlchemy models
├── chains/              # AI processing chains
├── core/                # Core utilities
├── services/            # Business logic services
├── streamlit_app.py     # Streamlit frontend
├── requirements.txt     # Python dependencies
└── README.md           # This file
📊 API Endpoints
Table
Copy
Method	Endpoint	Description
GET	/	Health check
POST	/analyze	Analyze resume vs JD
POST	/analyze/upload	Analyze uploaded files
GET	/analyses	Get analysis history
GET	/analysis/{id}	Get specific analysis
