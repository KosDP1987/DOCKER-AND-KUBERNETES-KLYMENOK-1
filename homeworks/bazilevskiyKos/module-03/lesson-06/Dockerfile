# FROM python:3.12-slim

# WORKDIR /app

# COPY ./apps/course-app/requirements.txt .
# RUN pip install -r requirements.txt

# COPY ./apps/course-app/ .

# ENV PYTHONPATH=/app

# EXPOSE 8001

# CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8001"]








FROM python:3.13-slim AS builder

WORKDIR /app

COPY apps/course-app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt


FROM python:3.13-slim

WORKDIR /app

COPY apps/course-app .
COPY --from=builder /usr/local /usr/local

RUN useradd -r -s /bin/false user && \
    chown -R user:user /app

USER user

EXPOSE 8001

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8001"]
