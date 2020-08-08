## Backend Routes
### HTML

- GET / StaticPagesController#root

## API Endpoints
## Users
- POST /api/users - Sign up a user
- GET /api/users/:user_id - Return all the users information
## Shelters
- POST /api/shelters - Sign up a shelter
- GET /api/shelters/:shelter_id - Return all the shelters information
## Dogs
- GET /api/videos/ - Return all dogs
- GET /api/videos/:video_id - Return a specific specific dog
- POST /api/videos/ - Creates a new dog
- PATCH /api/videos/:video_id - Edit a dog
## Appointments
- GET /api/appointments/ - Return all appointments
- GET /api/appointments/:appointment_id - Return a specific appointment
- POST /api/appointment/ - Creates a new appointment
- PATCH /api/appointment/:appointment_id - Edit an appointment
- DELETE /api/appointments/:appointment_id - Delete an appointment
## Comments
- POST /api/comments/comment_id - Add a comment to a video
- DELETE /api/comments/:comment_id - Remove a comment
- PATCH /api/comments/:comment_id - Edit a comment