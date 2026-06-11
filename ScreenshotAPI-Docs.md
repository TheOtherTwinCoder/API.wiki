# Welcome to the ScreenshotAPI docs!

Hey everyone!

I love creating apps, but I've always wanted an easier way to screenshot websites by using a simple fetch :)

That's why I created ScreenshotAPI - an easy way to create screenshots of the start of a webpage - but even the full webpage (top to bottom)!

Try it out at [this website!](https://api-1-1k93.onrender.com/)

### GET Requests
1. /about
2. /howtouse
3. /APIKEY/(any website)
4. /APIKEY/(any website), fullpage <-- add ", fullpage" to the end of a website to screenshot the entire page!

> [!NOTE]
> API Keys: Include an API Key for the website to work! Demo key pasted below!

> [!CAUTION]
> Note: Do NOT add "https://" to the start of a website! This will cause your request to fail!



### POST (for feedback)
There's also a POST request available for feedback! Here's an example of how to send a feedback POST request through CURL.

curl -X POST "https://api-1-1k93.onrender.com/feedback/" \
-H "Content-Type: application/json" \
-d '{
  "feedback": "Great API! :)",
  "name": "Orpheus"
}' 
>[!NOTE]
> Note: There's more ways to send a POST request, this is just one of them!


### DEMO KEY: SCAPICGLg66znNb6vzsuC