ctDynamicsSL has the ability to be accessed via RESTful API calls.

### Prerequisites

To start with ctDynamicsSL, you must have the following: 

* Have a license to ctDynamicsSL web services
* Have the web services installed and configured to integrate to your Dynamics SL ERP system
* APIKey:  This is an application API key your ctDynamicsSL administrator will give you
* Secret Key:  This is a secret pass code your ctDynamicsSL administrator will give you

### Authentication for ctDynamicsSL requires the following
You must pass a custom HTTP Header called Authentication to the web REST API service.  This is in the form of the following information:


- Create a string with the following information:  APIKey + ',' + SecretKey
- Take the output of the that string and a Base64 string.

And example in c# to create such a string is as follows:

	System.Convert.ToBase64String(System.Text.Encoding.UTF8.GetBytes(APIKey + "," + SecretKey));

You would then pass that as an HTTP Header called "Authorization".  An example in c# would be as following:


    HttpWebRequest request = (HttpWebRequest)WebRequest.Create("http://myServer/myEndpoint);
    request.Method = "POST";
    request.ContentType = "application/json";
	request.Headers.Add("Authorization", "[MyBase64AuthString]");

Looking at the code example, you would replace the *[MyBase64AuthString]* with your authorization string.  You would also change the URL in the WebRequest.Create() to match the endpoint you are accessing.
