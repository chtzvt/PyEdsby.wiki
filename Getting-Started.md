Instantiating and using PyEdsby is very simple. Here's a short example:

```python
# PyEdsby requires the python-requests and JSON modules.
# This import is also at the top of the PyEdsby class file. 
import requests, json 
# You'll need to import the PyEdsby class to actually use it, silly:)
from edsby import Edsby

"""
  Create an instance of PyEdsby
  You'll need to provide the hostname of your Edsby instance here (e.g. sdhc.edsby.com)
  You'll also have to supply your username and password.

   Note: Yes, this means you have to include your credentials in cleartext. Edsby has no kind of credential
  provisioning or IAM available, so we have to open a session in the same way that the browser does, by POSTing
  your credentials to the login endpoint.
"""
edsby = Edsby(host='your_host.edsby.com', username='your_username', password='your_password')

# To start off with something easy, let's print all of your class averages.
print json.dumps( edsby.getAllClassAverages() )
```

For a more in-depth example, check out [example.py](https://github.com/ctrezevant/PyEdsby/blob/master/examples/example.py), or the [other examples available](https://github.com/ctrezevant/PyEdsby/blob/master/examples/).
