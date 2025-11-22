# Example API

## Start the server (development)
Use the `Makefile` dev target (requires `cargo-watch`) or run directly with `cargo run`:

```bash
# with make (auto-rebuilds on source changes)
make dev

# or run directly
cargo run
```

## POST /owner
Create an owner record.

```bash
curl --location 'http://localhost:5001/owner' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "name": "Joe Bloggs",
        "email": "joe.bloggs@example.org",
        "phone": "+44800001066",
        "address": "123 Main St"
    }'
```

Example success response (201 Created):

```json
{
    "id": "66080390d0e4f489a8e0bbd0",
    "name": "Joe Bloggs",
    "email": "joe.bloggs@example.org",
    "phone": "+44800001066",
    "address": "123 Main St",
    "created_at": "2024-04-01T12:00:00Z"
}
```

## POST /dog
Create a dog belonging to an owner (pass owner id).

```bash
curl --location 'http://localhost:5001/dog' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "owner": "69224d0ec420cb796f4f1c47",
        "name": "Chuffey",
        "age": 7,
        "breed": "Miniature Schnauzer"
    }'
```

Example success response (201 Created):

```json
{
    "id": "66080390d0e4f489a8e0bbd1",
    "owner": "66080390d0e4f489a8e0bbd0",
    "name": "Chuffey",
    "age": 7,
    "breed": "Miniature Schnauzer",
    "created_at": "2024-04-01T12:05:00Z"
}
```

## POST /booking
Create a booking for an owner. `start_time` should be an ISO 8601 datetime.

```bash
curl --location 'http://localhost:5001/booking' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "owner": "69224d0ec420cb796f4f1c47",
        "start_time": "2024-04-30T10:00:00.000Z",
        "duration_in_minutes": 30
    }'
```

Example success response (201 Created):

```json
{
    "id": "66080390d0e4f489a8e0bbd2",
    "owner": "66080390d0e4f489a8e0bbd0",
    "start_time": "2024-04-30T10:00:00.000Z",
    "duration_in_minutes": 30,
    "status": "confirmed",
    "created_at": "2024-04-01T12:10:00Z"
}
```

## GET /bookings
List upcoming bookings.

```bash
curl --location 'http://localhost:5001/bookings'
```

Example success response (200 OK):

```json
[
    {
        "id": "66080390d0e4f489a8e0bbd2",
        "owner": "66080390d0e4f489a8e0bbd0",
        "start_time": "2024-04-30T10:00:00.000Z",
        "duration_in_minutes": 30,
        "status": "confirmed"
    }
]
```

## PUT /booking/{id}/cancel
Cancel a booking by id.

```bash
curl --location --request PUT 'http://localhost:5001/booking/66080390d0e4f489a8e0bbd2/cancel'
```

Example success response (200 OK):

```json
{
    "id": "66080390d0e4f489a8e0bbd2",
    "status": "cancelled",
    "cancelled_at": "2024-04-01T12:15:00Z"
}
```

## Error responses
Common error responses are JSON with an `error` field. Example (400 Bad Request):

```json
{
    "error": "invalid_request",
    "message": "`owner` field is required"
}
```

If you'd like I can also add OpenAPI/Swagger examples or exact response schemas.