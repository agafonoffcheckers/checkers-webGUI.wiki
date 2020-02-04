## Description
An API for POST and GET requests.
### Usage:
Use `APIRequest` class for `GET` and `POST` methods.
All data is presented in `JSON` format.

### Methods: 

<table><tr><th>Method</th><th>Params</th><th>Return</th></tr><tr><td>APIRequest.GET(url)</td><td>url {string}<br>(an url wich will execute request)<br></td><td>Promise</td></tr><tr><td>APIRequest.POST(url, data)</td><td>url {string}<br>(an url which will execute request)<br>data {object}<br>(an object which will set into body of POST method)</td><td>Promise<br></td></tr></table>

## Example:
./info.json:
`{
"name": "Alex",
"age": 12
}`

`APIRequest.GET('https://agafonoffcheckers/services/info.json').then(response => console.log(response))`

expected output: `{"name":"Alex", "age": 12}`