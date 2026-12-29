# Stores REST API – Test Automation

![Tests](https://github.com/KristinaPlamenova/QA/actions/workflows/tests.yml/badge.svg)

A REST API for stores, items and users, covered with automated tests at every level.
Built while following the "Automated Software Testing with Python" course.

## Tests

- **Unit** – models in isolation
- **Integration** – models working with the database
- **System** – API endpoints through the Flask test client
- **Postman / Newman** – requests against the running application

The 31 Python tests run automatically on every push with GitHub Actions.

## Tech stack

Python 3.10, Flask, Flask-RESTful, Flask-JWT, Flask-SQLAlchemy, unittest, Postman, Newman, GitHub Actions

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install Flask Flask-RESTful Flask-JWT Flask-SQLAlchemy
pip install "Flask==2.2.5" "Werkzeug==2.2.3" "PyJWT==1.7.1"
```

## Run the Python tests

```bash
python -m unittest discover -s tests -t .
```

## Run the Postman tests

Start the app with an empty database (`python app.py`), then in another terminal:

```bash
newman run stores-rest-api.postman_collection.json -e stores-rest-api.postman_environment.json --folder "User create store and item"
```
