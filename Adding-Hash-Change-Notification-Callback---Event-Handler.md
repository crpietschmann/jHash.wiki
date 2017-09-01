## What is a Hash Change Notification Callback?

A Hash Change Notification Callback is a function or method that will be called when the "hashchange" event is fired when the "location.hash" value is changed.

jHash provides cross-browser support for handling the HTML5 "hashchange" event.

## Attaching "hashchange" Event Handler

A "hashchange" event handler can be added by using the "jHash.change" method by passing in the callback function or method to use for the handler.

```
// add cross-browser "hashchange" event a handler
jHash.change(function() {
    // called when "hashchange" event is fired
    // perform some action
});
```