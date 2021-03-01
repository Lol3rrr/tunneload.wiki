# Middlewares
## Purpose
Middlewares allow you to modify HTTP Requests/Responses before they get forwarded to your services and clients.

## Structure
### Creating a Middleware
Each Middleware consists of a Name and an Action that should be performed when it is applied to a Request/Response

### Using a Middleware
To use a middleware, you just have to specify the Name of it when creating a new Rule/Route