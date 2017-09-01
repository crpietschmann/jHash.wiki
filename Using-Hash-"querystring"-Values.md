## What is a Hash "querystring"?

There is the concept of querystring values in server-side web development. Querystring values allow you to send data in the form of key/value pairs to the application via the URL. In jHash the concept of Hash Querystring works the same way, except they are never sent to the server.

The querystring values are defined in the Hash after the "?".

Here are some example URL's:

```
// single querystring value
http://localhost/page.htm#?name=Chris

// multiple querystring values
http://localhost/page.htm#?name=Chris&location=WI

// both root and querystring values
http://localhost/page.htm#SomeValue?name=Chris
```

If you are unfamiliar with what the hash "root" value is then please go look at the "Using Hash "root" values" article.

## Get Hash Querystring Values by Name / Key

Values can be retrieved from the Hash Querystring using the "jHash.val" method, by passing in the name of the querystring value.

Also, the name (or key) of the hash querystring values are not case sensitive with this method.

```
// get the "name" querystring value
var n = jHash.val('name');

// get the "location" querystring value
var l = jHash.val('location');
```

## Get All Hash Querystring Values as Object

All the Hash Querystring values can be retrieved with a single call to the "jHash.val" method, by not passing in any arguments.

```
// get all hash querystring values
var queryValues = jHash.val();

// get each individual value from the object
var n = queryValues.name;
var l = queyrValues.location;
```

## Set Hash Querystring Values

The Hash Querystring values can be set using the "jHash.val" method, by passing it a javascript object. The API automatically handles serializing the object to a string representation and adds it to the "location.hash".

```
// set some querystring values
jHash.val({
    name: 'Chris',
    location: 'WI'
});
```

## Set Both Root and Querystring Values Simultaniously

Both the Hash Root and Querystring values can be set at the same time using the "jHash.set" method.

If you are unfamiliar with what the hash "root" value is then please go look at the "Using Hash "root" values" article.

```
// set both a has root value of "SomeValue"
// and querystring values
jHash.set('SomeValue', {
    name: 'Chris',
    location: 'WI'
});
```