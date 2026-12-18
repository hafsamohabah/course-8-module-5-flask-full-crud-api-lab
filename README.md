
# Flask Full CRUD RESTful API

## Project Overview

This project is a simple Event Management RESTful API developed using Python and Flask.

The API allows users to create, retrieve, update, and delete events using standard HTTP methods. It uses an in-memory list of Python objects to simulate database storage.

## Technologies Used

- Python 3.12
- Flask 3.1.3
- Pytest
- Pipenv
- Git and GitHub

## Repository

GitHub: https://github.com/hafsamohabah/course-8-module-5-flask-full-crud-api-lab

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/hafsamohabah/course-8-module-5-flask-full-crud-api-lab.git
cd course-8-module-5-flask-full-crud-api-lab
```

### 2. Install Dependencies

```bash
pipenv install
```

### 3. Run the Application

```bash
pipenv run python app.py
```

The application runs locally at:

http://127.0.0.1:5000

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | / | Returns a welcome message |
| GET | /events | Retrieves all events |
| POST | /events | Creates a new event |
| PATCH | /events/<id> | Updates an existing event |
| DELETE | /events/<id> | Deletes an event |

## Example Requests and Responses

### 1. Welcome Message

**GET /**

Response:

```json
{
  "message": "Welcome to the Events API!"
}
```

### 2. Retrieve All Events

**GET /events**

Response:

```json
[
  {
    "id": 1,
    "title": "Tech Meetup"
  },
  {
    "id": 2,
    "title": "Python Workshop"
  }
]
```

### 3. Create an Event

**POST /events**

Request body:

```json
{
  "title": "Hackathon"
}
```

Response (201 Created):

```json
{
  "id": 3,
  "title": "Hackathon"
}
```

### 4. Update an Event

**PATCH /events/1**

Request body:

```json
{
  "title": "Hackathon 2025"
}
```

Response (200 OK):

```json
{
  "id": 1,
  "title": "Hackathon 2025"
}
```

### 5. Delete an Event

**DELETE /events/2**

Response:

204 No Content

## Input Validation and Error Handling

The API validates incoming JSON requests and provides meaningful error messages.

- **201 Created:** Event successfully created.
- **200 OK:** Event successfully updated.
- **204 No Content:** Event successfully deleted.
- **400 Bad Request:** Invalid JSON or missing/invalid event title.
- **404 Not Found:** Requested event does not exist.

## Testing

The application includes automated tests using Pytest.

Run the tests with:

```bash
pipenv run pytest -v
```

The tests cover:

- Creating an event.
- Updating an existing event.
- Handling an event that does not exist during an update.
- Deleting an event.
- Handling an event that does not exist during deletion.

## Data Storage

This project uses an in-memory Python list to store Event objects.

Changes are maintained while the application is running. Data resets when the application restarts.

## Author

Hafsa Mohammed Abdirahman
