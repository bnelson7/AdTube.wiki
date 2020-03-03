# **Backend Routes**
## HTML
*  ```GET / StaticPagesController#root```
## API Endpoints
### **users**
* ```GET /api/users/:id```
* ```POST /api/users```
### **session**
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### **videos**
* ```GET /api/videos```
* ```GET /api/videos/:id```
* ```POST /api/videos```
* ```DELETE /api/videos/:id```
### **likes**
* ```POST /api/videos/:video_id/likes```
* ```DELETE /api/videos/:video_id/likes```
### **comments**
* ```POST /api/videos/:video_id/comments```
* ```DELETE /api/videos/:video_id/comments/:comment_id```
* ```PATCH /api/videos/:video_id/comments/:comment_id```