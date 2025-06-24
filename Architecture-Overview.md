The application is built on a modular, multi-layered architecture to separate concerns between data processing, application logic, and presentation. 

Data Sources: Raw data is sourced from app exports (export.xml, strong.csv, etc.) and a local knowledge_base folder containing PDF/DOCX research documents. 

Data Pipeline: A set of Python scripts (run_pipeline.py, etc.) is responsible for parsing, cleaning, unifying, and embedding the raw data.  This pipeline populates the PostgreSQL database.

Data Layer: A local PostgreSQL database (health_coach_db) acts as the central, persistent store for all processed data, including daily summaries, workout details, chat history, knowledge embeddings, and pipeline run history. 

AI Core: The "brain" of the application, contained in app.py.  For every user question, it assembles a "Smart Context" prompt by retrieving relevant knowledge, conversational history, and recent health data from the database.  This context-rich prompt is then sent to the Google Gemini API for analysis. 

Presentation Layer: A local web interface powered by a Flask server (app.py) and a single-page HTML/CSS/JavaScript file (index.html).  This provides a user-friendly chat window for interacting with the AI coach.