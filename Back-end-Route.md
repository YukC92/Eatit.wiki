# **HTML** 

* `GET /` Static_page#root

## **API**

### **users**
* `POST: /api/users` sign up
* `GET: /api/users`

### **session**

* `POST: /api/session` login
* `DELETE: /api/session` logout

### **business**

* `GET: /api/businesses` return an index of restaurants
* `GET /api/restaurants/:id` returns a restaurant
* `POST /api/restaurants` create a restaurant
* `PATCH /api/restaurants/:id` edit an existing restaurant
* `DELETE /api/restaurants/:id` delete a restaurant

### **reviews**
* `POST /api/restaurant/:restaurant_id/reviews` write a review
* `DELETE /api/restaurant/:restaurant_id/reviews/:review_id` delete a review
* `EDIT /api/restaurant/:restaurant_id/reviews/:review_id` edit a review