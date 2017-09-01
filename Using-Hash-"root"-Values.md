## What is the Hash "root"?

The Hash "root" is basically a plain "location.hash" value.

Here's a sample url with a hash value specified:

```
http://localhost/page.htm#SomeValue
```

In this example, the value "SomeValue" is the "location.hash" value. In this case, this is also the hash "root" value.

### Getting the Hash "root"

The Hash "root" can be retrieved using the "jHash.root" method, and jHash handles retrieving the "location.hash" for you.

```
// get hash "root" value from the above url example
var rootValue = jHash.root();
// rootValue now equals "SomeValue"
```

## Setting the Hash "root"

The Hash "root" can be set using the "jHash.root" method, and jHash handles setting the "location.hash" for you.

```
// set hash "root" to "SomeValue"
jHash.root('SomeValue');
```