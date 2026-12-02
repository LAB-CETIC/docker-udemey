FROM python:3.13-slim

COPY requirements.txt student_age.py /

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3-dev \
    libsasl2-dev \
    libldap2-dev \
    libssl-dev \
    gcc \
    && rm -rf /var/lib/apt/lists/*
RUN pip3 install --no-cache-dir -r /requirements.txt

COPY . .

VOLUME ["/data"]

EXPOSE 5000

CMD [ "python", "./student_age.py" ]
