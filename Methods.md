* `init(ip)`

Initiates a test post request with the IP (string) given and checks whether it's an OrderSoft server. Returns status of request (string).

* 'authenticate(username, password)`

Given a username (string) and password (string) with attempt to authenticate with server. Returns status (string).

* `getOrder(tableNum)`

Given a table number (integer) returns order (javascript object)

* `submitOrder(order)`

Given a javascript object, will send it to the main database and return a status. Either "OK", "SESSION_EXPIRED", "INVALID", "UNAUTHORISED"

* `editOrder(tableNum, item, change)`

Given a table number and item to change, will change the item to change

* `markOrderMade(tableNum)`

Given a table number, will mark the order as made to notify floor staff

* `markDishMade(tableNum, dish)`

Given a table number and a dish in the order, will mark the dish as made to notify floor staff

* `markOrderPaid(tableNum)`

Given a table number, will mark the order as finished and will store the data in a database

* `getDishes()`

Returns javascript object of all dishes in database

* `addDish(name, price, description)`

Given the name, price and description of a dish, will add it to the database

* `changeDish(name, element, change)`

Given the name and element of a dish, will change the value of element to change

