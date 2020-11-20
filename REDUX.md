Redux needs different configuration for server and client.

in client redux, we call action creator which makes ajax request, when that request resolves, redux store gets updated automatically. But on the server, if we fetch data from action creator, we need to know when the request is completed so we can render the app to string and ship it down to the browser. 

In redux, we will have same rehydration process similar to router setup. Our server will fetch the data, store it and pass it to the client with a script tag. So we do not use `Provider` on the server store setup. We have to make sure we populate the store before we call the `renderToString()`. That is why, stored will be created inside the route handler and will be shipped down with the `renderer(req,store)`. we pass the `req` as an argument to provide the `req.path` to `BrowserRouter` and store to provide the current state to the client store. 

To make sure that we render our app after all data has been fetched, we are going to change our route configuration.  with using **react-router-config** package, we will see the incoming request and decide which components to render and check if that component has to fetch some data, if it does, it will wait till data fetching is completed. therea are 3 steps to handle the data completion on the server:

1- If a component needs to fetch some data, we write a fetchData function and fetch the data.
2- in server/index.ts, when react-router-config's matchRouter() decides which component's have to be rendered, it will also run all the fetchData functions inside of each component. fetchData() is like `getServerSideProps` in next.js. 
3-when we call those fetchData(), we pass in the redux store and we manually dispatch action creator. So essentially those action creators are going to do the data fetching. this will return a promise and we wait for this promise to be resolved. 

After we populate the store on the server, we need to  pass it to the client inside html template with a script tag. Otherwise, if we use the data inside the store on the server in our components, and then ship it to the browser, we will see this common error:

       Expected server HTML to contain ......

`    <script> window.INITIAL_STATE=${serialize(store.getState())} </script>`

    serialize is a function that takes a string and will convert the "</>" around script tags to unicode equivalent. React protect against xss attacks only components that react renders. but since we are getting this data from outside, we need to make sure that there is no executable code inside of it. 

   On the browser, we pass this to the redux store as the inital state.

```
declare global {`
  `interface Window {`
    `INITIAL_STATE: any;`
  `}`
`}`

`window.INITIAL_STATE = window.INITIAL_STATE || {};`

`export const store = createStore(`
  `reducers,`
  `window.INITIAL_STATE,`
  `applyMiddleware(...middlewares)`
`);
```

