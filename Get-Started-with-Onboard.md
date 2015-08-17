Welcome to Get Onboard!

## Step 1
After creating your app, copy the REST URL

![rest URL](http://i.imgur.com/NBg56qK.png)

## Step 2
Send POST request to the REST URL with the following parameters to save the data as csv:  
**first_name**, **last_name**, **email**  
(Optionally you can add **redirect_url** as the destination url that will be redirected to after form submission)

![parameters](http://i.imgur.com/bfLijJa.png)

Note : It is advised to send the POST request via AJAX call as waiting for the redirect may take around 5 seconds due to dropbox write processing