To run this project, follow these setup steps:

Clone Repository: Clone the repository from GitHub to your local machine.

Set Up Virtual Environment: Create and activate a Python virtual environment.
python3 -m venv venv
source venv/bin/activate

Install Dependencies: Install all required Python packages. It is recommended to create a requirements.txt file for this.
pip install -r requirements.txt

Set Up PostgreSQL: Ensure you have a local PostgreSQL server running. Create the health_coach_db database and the necessary tables by running the create_db_tables.py script.

Configure API Keys: Create a .env file in the project root and add your GEMINI_API_KEY.  The application is designed to load this key securely. 

Add Data and Knowledge:
Place your data export files (export.xml, strong.csv, etc.) into the data_exports folder. 
Place your research documents (.pdf, .docx) into the knowledge_base folder. 

Run Initial Pipelines:
First, populate the knowledge base by running python3 build_knowledge_base.py. 
Then, load all your health data by running python3 run_pipeline.py. 