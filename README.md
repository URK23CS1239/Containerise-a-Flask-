Containerise Flask App using Docker
📌 Step 1: Create app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Flask app running in Docker!"

app.run(host='0.0.0.0', port=5000)
📌 Step 2: Create requirements.txt
flask
📌 Step 3: Create Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
📌 Step 4: Build Image
docker build -t flask-app .
📌 Step 5: Run Container
docker run -d -p 5000:5000 flask-app
📌 Step 6: Check Running Containers
docker ps
🎯 Output

👉 Open browser:
http://localhost:5000
