# Targét API endpoints

## Current API endpoints

### Authenticates a user
- route: /api/auth/
- method: "GET"

### Logs a user in
- route: /api/auth/login"
- method: "POST" 

### Logs a user out
- route: /api/auth/logout
- method: "GET" 

### Creates a new user and logs them in
- route: /api/auth/signup
- method: "POST"

### returns JSON unauthorized if user is not logged in
- route: /api/auth/unauthorized
- method: "GET"

### Gets all carts based on current user id
- route: /api/carts
- method: "GET"

### Finds specific cart based on id and deletes it
- route: /api/carts/<int:id>
- method: "DELETE"

### Finds all current user carts and deletes them
- route: /api/carts/remove
- method: "DELETE"

### Finds all current user carts, turns them into wishlists and then deletes the carts 
- route: /api/carts/wishlist
- method: "DELETE"

### Gets a list of all current API Routes 
- route: /api/docs
- method: "GET"

### Get all items 
- route: /api/items
- method: "GET"

### Get specific item based on id
- route: /api/items/<int:id>
- method: "GET"

### Get all reviews
- route: /api/reviews"
- method: "GET"

### Update review based on id
- route: /api/reviews/<int:id>"
- method: "PUT"

### Delete specific review based on id
- route: /api/reviews/delete/<int:id>
- method: "DELETE"
    
### Get all users
- route: /api/users/
- method: "GET"

### Get specific user based on id
- route: /api/users/<int:id>
- method: "GET"

### Get all wishlists based on current user id
- route: /api/wishlists
- method: "GET"

### Delete a specific wishlist from user
- route: /api/wishlists/<int:id>
- method: "DELETE"

### Delete all wishlists and make them into carts for user
- route: /api/wishlists/remove
- method: "DELETE"

### Delete all wishlists for user
- route: /api/wishlists/removed
- method: "DELETE"