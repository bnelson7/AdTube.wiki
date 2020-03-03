# **Backend Routes**
## HTML
*  ```GET / StaticPagesController#root```
## API Endpoints
### **users**
* ```GET /api/users/:id``` - redirects to users account 
* ```POST /api/users``` - signs up new user
### **session**
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### **videos**
* ```GET /api/videos``` - return all videos (filtered by data/params)
* ```GET /api/videos/:id``` - returns a video
* ```POST /api/videos``` - uploads a video
* ```DELETE /api/videos/:id``` - removes a video
### **likes**
* ```POST /api/videos/:video_id/likes``` - likes a video
* ```DELETE /api/videos/:video_id/likes``` - dislikes a video
### **comments**
* ```POST /api/videos/:video_id/comments``` - creates a comment on a video
* ```DELETE /api/videos/:video_id/comments/:comment_id``` - removes a comment from a video
* ```PATCH /api/videos/:video_id/comments/:comment_id``` - edits a comment on video