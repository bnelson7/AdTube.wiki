# **Backend Routes**
## HTML
*  ```GET / StaticPagesController#root```
## API Endpoints
### **users**
* ```GET /api/users```
* ```POST /api/users```
### **session**
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### **uploads**
* ```GET /api/uploads```
* ```GET /api/uploads/:id```
* ```POST /api/uploads```
* ```DELETE /api/uploads/:id```
### **likes**
* ```POST /api/uploads/:upload_id/likes```
* ```DELETE /api/uploads/:upload_id/likes```
### **comments**
* ```POST /api/uploads/:upload_id/comments```
* ```DELETE /api/uploads/:upload_id/comments```
* ```PATCH /api/uploads/:upload_id/comments```