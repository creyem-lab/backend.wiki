To avoid CORS issues use
``` python
@app.after_request
def fixorigin(resp):
 if request.method != 'OPTIONS' and 'Origin' in request.headers:
    resp.headers['Access-Control-Allow-Origin'] = request.headers['Origin']
 return resp
```
