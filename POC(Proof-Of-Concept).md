# Yelp Fusion API

Created an app with Yelp fusion API and received the credentials and access token.

Was able to receive responses from the API using Postman but when trying to implement the code in local, it was breaking with the below error 

XMLHttpRequest cannot load https://api.yelp.com/oauth2/token. Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:3000' is therefore not allowed access. The response had HTTP status code 404.

Error is because of CORS and will be implemented once professor goes through this in the class