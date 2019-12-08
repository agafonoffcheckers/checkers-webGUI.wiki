## Description
An API for POST and GET requests.
### Usage:
Use `APIRequest` class for `GET` and `POST` methods.
All data is presented in JSON format.
#### GET
`APIRequest.GET(url)`

##### Params:
- `url` - an url wich will execute request.
#### Returns:
- Promise

#### POST
`APIRequest.POST(url, data)`
#### Params:
- `url` - an url which will execute request.
- `data` - an [object] which will set into body of `POST` method.
#### Returns:
- Promise
## Example:
./info.json:
`{
"name": "Alex",
"age": 12
}`

`APIRequest.GET('https://agafonoffcheckers/services/info.json').then(response => console.log(response))`

expected output: `{"name":"Alex", "age": 12}`