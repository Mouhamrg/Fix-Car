FROM python:3.14-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

RUN useradd --create-home appuser

USER appuser

CMD ["gunicorn", "fixmycar_backend.wsgi:application", "--bind", "0.0.0.0:8000"]
