Welcome to the typrescript-reactSSR wiki!
The goal of this project is to create a ts-node-react-ssr boilerplate. 
The most important thing for server-side apps, we should not send server specific code to the client. That is why this app two bundles, for client and server. We can import components from client side to server but we should never import anything from the server to client. Client bundle will be publicly available in "public" folder, so after we ship down the html template, client can make a second request to get the "client-bundle" so it can handle the events and navigation. 

`ReactDOM.hydrate(React.createElement(Home), document.getElementById("root"));`

The code that has been sent from server is static. It is just plain html. `ReactDOM.hydrate()` will kinda resurrect that static code. 

## Navigation
Express will not be applying any routing rules, it will delegate the routing to react-router.
BrowserRouter does not work on the server, because it is designated to read the address bar and we do not have address bar on the server. StaticRouter is used on the server when React hydrates the received code, BrowserRouter will take the control. They both will consume the same Routing file slightly differently. 

StaticRouter will pass the incoming request path to the Browser via the `location` prop. 