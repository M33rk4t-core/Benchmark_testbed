FROM python:3.12-slim
WORKDIR /srv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
COPY catalog ./catalog
EXPOSE 8089
CMD ["uvicorn", "app:app", "--host", "127.0.0.1", "--port", "8089"]
