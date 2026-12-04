# mention base image from which we will start building
# Docker will pull this image and use as the base image to package our application
FROM python:3.12-slim 

# since docker has its own file system inside so the below command will do two thing mkdir and cd app (working directory)
WORKDIR /app 

COPY requirements.txt .

# installing all the dependencies that is present inside requirement.txt
RUN pip install -r requirements.txt

COPY . .

# the above instructions and command will get executed only once unless any changes but if everything is all right the cbelow command only gets executed
CMD [ "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000" ]

# docker layers: layer caching: you need to ensure that whichever layer will change the most goes in the later stage