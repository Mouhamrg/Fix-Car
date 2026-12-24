FROM python:3.14-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
ENV DB_PATH=/data/db.sqlite3
 
WORKDIR /app
RUN mkdir -p /data

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

RUN useradd --create-home appuser \
    && chown -R appuser:appuser /data /app

USER appuser

CMD ["gunicorn", "fixmycar_backend.wsgi:application", "--bind", "0.0.0.0:8000"]
