1. Create an empty project directory. 
   mkdir mydjangoproject
 
2. Create a new file called Dockerfile in your project directory.
    vim Dockerfile
   
* FROM python:3
* ENV PYTHONUNBUFFERED 1
* RUN mkdir /code
* WORKDIR /code
* COPY requirements.txt /code/
* RUN pip install -r requirements.txt
* COPY . /code/
