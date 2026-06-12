# Welcome to the UniAPI docs!

Hey everyone!

I love creating apps, but I've always wanted an easier way to do many things by using a simple fetch :)

That's why I created UniAPI - an easy way to do many things a DEV might need to do!

Try it out at [this website!](https://api-1-1k93.onrender.com/)

### GET Requests
1. /about
2. /APIKEY/(any website)
3. /APIKEY/(any website), fullpage <-- add ", fullpage" to the end of a website to screenshot the entire page!
4. /wordcount
5. /title/{url}
6. /ip-geo/{ip}

> [!WARNING]
> API Keys: Include an API Key for the website to work! Demo key pasted below!

> [!CAUTION]
> Do NOT add "https://" to the start of a website! This will cause your request to fail!



### POST (for feedback)
There's also a POST request available for feedback! Here's an example of how to send a feedback POST request through CURL.

curl -X POST "https://api-1-1k93.onrender.com/feedback/" \
-H "Content-Type: application/json" \
-d '{
  "feedback": "Great API! :)",
  "name": "Orpheus"
}' 
>[!TIP]
> There's more ways to send a POST request, this is just one of them!


### DEMO KEY: SCAPICGLg66znNb6vzsuC