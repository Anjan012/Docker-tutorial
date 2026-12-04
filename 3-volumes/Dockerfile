# A volume is sit outside the docker file system and it will help you persist all the data you require (eg: media uploads, database records, app logs)

FROM python:3.12-slim 

WORKDIR /app 

COPY requirements.txt .

RUN pip install -r requirements.txt

ENV DATA_DIR=/data

COPY . .

CMD [ "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000" ]


# just because we delete our container it deletes the data it shouldn't happen, in typical workflow containers are very disposable