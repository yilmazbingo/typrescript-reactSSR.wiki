Redux needs different configuration for server and client.

in client redux, we call action creator which makes ajax request, when that request resolves, redux store gets updated automatically. But on the server, if we fetch data from action creator, we need to know when the request is completed so we can render the app to string and ship it down to the browser. 

In redux, we will have same rehydration process similar to router setup. Our server will fetch the data, store it and pass it to the client with a script tag. So we do not use `Provider` on the server store setup. We have to make sure we populate the store before we call the `renderToString()`. That is why, stored will be created inside the route handler and will be shipped down with the `renderer(req,store)`. we pass the `req` as an argument to provide the `req.path` to `BrowserRouter` and store to provide the current state to the client store. 


