#### Information of services
- Server path: (http/https)://daily-scrum-api.herokuapp.com
- Authorization:
- Data-type: application/json

#### Users
```
POST    /users/signup
POST    /users/login
POST    /users/logout
GET     /users/find
GET     /users/${id}/detail
```

#### Tasks
```
GET    /tasks/all
GET    /tasks/find
GET    /tasks/${id}/detail
POST   /tasks/
PUT    /tasks/${id}
DELETE /tasks/&{id}
```

#### Projects
```
GET    /projects/all
GET    /projects/find
GET    /projects/${id}/detail
POST   /projects/
PUT    /projects/${id}
DELETE /projects/&{id}
```
#### UserProject
```
GET    /user-project/all
GET    /user-project/find
GET    /user-project/${id}/detail
POST   /user-project/
PUT    /user-project/${id}
DELETE /user-project/&{id}
```