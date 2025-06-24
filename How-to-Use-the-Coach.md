1. Updating Your Health Data

When you have new export files from your health apps:

Place the new files into the data_exports folder.
Run the master pipeline script from your terminal: python3 run_pipeline.py.
The script will automatically detect the new files and update the database. 
2. Updating the AI's Knowledge

When you have new research documents:

Add the new .pdf or .docx files to the knowledge_base folder. 
Run the knowledge base builder script: python3 build_knowledge_base.py.
The script will process and embed the new documents, making them available to the AI. 
3. Chatting with the Coach

Start the web server by running the Flask application from your terminal: python3 app.py. 
Open your web browser and navigate to the local address provided (e.g., http://157.0.0.2:9000).
Use the chat interface to ask questions about your data. 