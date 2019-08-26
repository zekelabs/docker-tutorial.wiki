1. Create an empty project directory. 
   mkdir mydjangoproject
 
2. Create a new file called Dockerfile in your project directory.
    
* vim Dockerfile   
* FROM python:3
* ENV PYTHONUNBUFFERED 1
* RUN mkdir /code
* WORKDIR /code
* COPY requirements.txt /code/
* RUN pip install -r requirements.txt
* COPY . /code/

3. Make requirements.txt
* vim requirements.txt
* Django>=2.0,<3.0
* psycopg2>=2.7,<3.0

4. Create docker-compose.yml
* version: '3'

* services:
*   db:
*     image: postgres
*   web:
*     build: .
*     command: python manage.py runserver 0.0.0.0:8000
*     volumes:
*       - .:/code
*     ports:
*       - "8000:8000"
*     depends_on:
*       - db