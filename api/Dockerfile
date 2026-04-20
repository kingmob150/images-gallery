FROM python:3.9
WORKDIR /app
EXPOSE 5050
COPY Pipfile ./
COPY Pipfile.lock ./
COPY requirements.txt ./
#RUN pip install pipenv==11.9.0
#RUN pipenv lock --requirements > requirements.txt
RUN pip install pipenv
RUN pip install -r requirements.txt
COPY .env.local .env.local
COPY . ./
CMD ["python", "main.py"]