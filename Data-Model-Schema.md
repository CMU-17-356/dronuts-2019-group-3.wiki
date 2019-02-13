# 1. Users - Ryan
### User ID
### Email
### Password
### Role (“customer” / “employee” / “admin”)
## Example:
### {
### 	“user_id” : “1”,
### 	“email” : “test@example.com”,
### 	“password” : “secret”,
### 	“role” : “customer”
### }
## Schema:
### {
### 	“user_id” : String, // Unique, Url-safe
### 	“email” : String,
### 	“password” : String, // Salted, Hashed Password
### 	“role” : “String” // Enum “customer”, “employee”, “admin”
### }

***

# 2. Drones - Judy
### Drone ID list
## Example:
### {
### 	“drone_id” : “1”
### }
## Schema:
### {
### 	“drone_id” : String // Unique, Url-safe
### }

***

# 3. Orders - Judy
### Order ID
### User ID
### Drone ID
### Item ID list
### Destination Latitude
### Destination Longitude
### Completion Status (“In-Progress”, “Delivered”, “Cancelled”)
### Time Order Placed*
### Time Order Delivered*
## Example:
### {
### 	“order_id” : “1”,
### 	“user_id” : “7”,
### 	“drone_id” : “5”,
### 	“items” : [“1”, “1”, “16”, “20”],
### 	“Destination_lat” : 45.00,
### 	“Destination_lon” : 73.00,
### “completion_status” : “Delivered”,
### “time_placed” : 11:00 02/12/19,
### “time_received” : 11:12 02/12/19
### }
## Schema:
### {
### 	“order_id” : String, // Unique, url-safe
### 	“user_id” : String,
### 	“drone_id” : String,
### 	“items” : [String], // references other Item objects
### 	“Destination_lat” : Double,
### 	“Destination_lon” : Double,
### “Completion_status” : String // Enum “In-Progress”, “Delivered”, “Cancelled”,
### “time_placed” : date,
### “time_received” : date
### }`

***

# 4. Items -Ryan
### Item ID
### Name
### Price
### Quantity in stock
### Image
### Description
## Example:
### {
### 	“item_id” : “1”,
### 	“name” : “Glazed Donut”,
### 	“price” : 1.00,
### 	“quantity” : 50,
### “Image” : glazed-donut.bin
### “description” : “This is out best seller …  made daily `enjoy!”
### }
## Schema:
### `{`
### 	`“item_id” : String, // Unique, Url-safe`
### 	`“name” : String, // Unique`
### 	`“price” : Double,`
### 	`“quantity” : Integer`
### 	`“Image” : glazed-donut.bin,`
### `“description” : “This is out best seller …  made daily enjoy!”`
### `}`


***
