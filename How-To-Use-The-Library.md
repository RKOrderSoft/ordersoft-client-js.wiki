Begin by creating a new instance of the class orderSoftClient.

```javascript
const kitchenClient = new orderSoftClient();
```

Initiate a test post to check the validity of an IP.

```javascript
kitchenClient.init("ip").then(resp => {
    console.log(resp);
});
```

Authenticate using a username and password.

```javascript
kitchenClient.authenticate("username","password");
```

```javascript
logout()
```