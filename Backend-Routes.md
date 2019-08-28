Backend Routes

Session

  -POST /api/session - login

  -DELETE /api/session - log out

Users

  -GET /api/users - returns user info

  -POST - sign up

Albums

  -GET /api/albums/:id - returns album

  -POST /api/albums - creates an album

  -DELETE /api/albums/:id - removes an album

Images

  -GET /api/images/:id - returns image

  -POST /api/images - creates an image

  -DELETE /api/images/:id - removes an image

COMMENTS

  -POST /api/images/:image_id/comments - writes a comment

  -DELETE /api/images/:image_id/comments - deletes a comment