Reflection Questions:
1. I think its important to reformat the data so that you can get a nice clean response and you dont have to parse through the extra JSON parts and its easier to read as "plain text".
2. Making the errors be custom instead of the actual message from axios helps to keep the client side clean and minimal without exposing the backend part of the code. its less jarring to users if they see a 404 instead of the entire axios error
3. If I wanted to give facts in another language I would set maybe a dropdown menu as the key to getting a new language and pass that value as an extra paramater to the api to get it so if I needed french for example I have the dropdown set to french and that sends an extra param to the api get request which displays that fact in that language. 
