## Getting a response
To fetch a resource, you need to first make and send a [`Request`](https://pituophis.readthedocs.io/en/latest/#pituophis.Request) in order to get a [`Response`](https://pituophis.readthedocs.io/en/latest/#pituophis.Response).

### [`pituophis.get()`](https://pituophis.readthedocs.io/en/latest/#pituophis.get)
**Returns: Response**

This function is the simplest way to get a Response, creating and sending the request for you from its parameters. You can use this if you don't need to manipulate a Request after it has been sent.
#### Example
```python
resp = pituophis.get('gopher.floodgap.com', port=70, path='/v2/vs', query='orange')
# More parameters are available as well, such as for fetching over TLS:
resp = pituophis.get('khzae.net', port=70, path='/', tls=True)
# You can also parse URLs:
resp = pituophis.get('gopher://gopher.floodgap.com:70/0/gopher/proxy')
```
### [`pituophis.parse_url()`](https://pituophis.readthedocs.io/en/latest/#pituophis.parse_url)
**Returns: Request**

The `pituophis.parse_url()` function takes a URL as input and returns a Request to match.
#### Example
```python
req = pituophis.parse_url('gopher://gopher.floodgap.com:70/0/gopher/proxy')
resp = req.get()
```
### [`pituophis.Request()`](https://pituophis.readthedocs.io/en/latest/#pituophis.Request)
**Returns: Request**

Use `Request()` to initialize a default Request object. You can set properties in the parameters or set them after the Request is initialized. Then, you can use `Request.get()` to fetch a Response.
#### Example
```python
req = pituophis.Request()
req.host = 'gopher.floodgap.com'
req.port = 70
req.path = '/'
resp = req.get()
# the Request has other properties you can change too, such as fetching through TLS and whether to verify the host when connecting through it. You can also store the item type, although that is not sent to the server.
# Note that ports and paths are set to 70 and / by default.
```
## Getting a URL from a Request
You can also see what URL the Request is equivalent to by calling `req.url()`.
## What to do with a Response
When you get a response from a server, you can use it as either:
- plain text (by `res.text()`, which returns a plain old string)
- a parsed menu (by `res.menu()`, which returns a List of [`Selector`](https://pituophis.readthedocs.io/en/latest/#pituophis.Selector)s ([Parsing menus](https://github.com/dotcomboom/Pituophis/wiki/Parsing-menus))
- a binary (`res.binary`, a Bytes object) ([Saving binaries](https://github.com/dotcomboom/Pituophis/wiki/Saving-binaries))

If you parsed a URL or set the Request's item type beforehand, you can tell which one to use by using `req.itype`  (a string).