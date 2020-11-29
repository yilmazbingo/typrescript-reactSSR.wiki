Welcome to the typrescript-reactSSR wiki!
The goal of this project is to create a ts-node-react-ssr boilerplate. 
The most important thing for server-side apps, we should not send server specific code to the client. That is why this app has two bundles, for client and server. We can import components from client side to server but we should never import anything from the server to client. Client bundle will be publicly available in "public" folder, so after we ship down the html template, client can make a second request to get the "client-bundle" so it can handle the events and navigation. 

`ReactDOM.hydrate(React.createElement(Home), document.getElementById("root"));`

The code that has been sent from server is static. It is just plain html. `ReactDOM.hydrate()` will kinda resurrect that static code. 

## Navigation
Express will not be applying any routing rules, it will delegate the routing to react-router.
BrowserRouter does not work on the server, because it is designated to read the address bar and we do not have address bar on the server. StaticRouter is used on the server when React hydrates the received code, BrowserRouter will take the control. They both will consume the same Routing file slightly differently. 

StaticRouter will pass the incoming request path to the Browser via the `location` prop. 

## NotFoundPage

In Routes component, under all other routes, we put NotFoundPage without 'path' prop. So if a user visits a route that is not specified in our app, it will see NotFoundPage with 200 status code. But, we need to send 404 status code from the server. 

StaticRouter has "context" prop which holds an object and it passes this object as a prop to the components that it renders. Its default value is empty object. 
ssr sounds scary but all we are doing is to write a function that returns html with data. in "helpers/renderer.ts" we have `renderer(req,store,context)`. We return this function in res.send()

```
app.get("*",(req,res)=>{}
// we do some work
res.send(renderer(req,store,context))
)
```

renderer() gets "req" arg from express.we create  "store"  before sending the renderer, so we can manually dispatch actions. we will be passing context() manually to renderer() and inside renderer() we will populate the StaticRouter's context prop. Key thing is to remember context prop contains the result of the component render. We are passing values from components to the context prop.
...
       <Provider store={store}>
          <StaticRouter location={req.path} context={context}>
            <div>{renderRoutes(Routes)}</div>
          </StaticRouter>
        </Provider>
...
StaticRouter's context is passed to components as "staticContext" prop. so Inside NotFoundPage, we write this:

`  staticContext.notFound = true `

then we tweak the route handler a little bit.
```
app.get("*",(req,res)=>{}
// we do some work
const context={}
const content=renderer(req,store,context)
if (context.notFound) {
      res.status(404);
    }
res.send()
)
```

