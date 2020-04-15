# Fidel Challenge

## Task 1

> Please explain briefly how programs, brands, and locations relate to each other in Fidel API. Audience is developers who see the API docs for the first time. This shouldn't be longer than a couple of sentences.

All `Program` endpoints in Fidel API are independent. You can send requests to them to perform specific actions such as creating a new program or listing all existing programs. All `Brand`-type endpoints are independent except for the `Create Brand User` endpoint which requires an existing `programId` in the URL. `Location` endpoints are mostly independent, except for the `List Locations by Brand` endpoint which requires an existing `brandId` in the URL, and `Create Location` endpoint requires a `programId` in the URL and a `brandId` field in the request content. 

The following animation shows the different URL structure for each HTTP request in Fidel API involving either `Brands`, `Programs`, or `Locations`.

![endpoints](https://user-images.githubusercontent.com/63585571/79260672-8cbaef00-7e86-11ea-9d5c-a87cb0705260.gif)

## Task 2
>Please write code samples in three programming languages of your choice to the Create Location endpoint (https://reference.fidel.uk/reference#create-location), based on the cURL example in the API reference.

My chosen languages are the following:
* Python
* PHP
* JavaScript

### Python

```
// importing libraries to support requests and read json content
import requests
import json

// declaring headers
url="https://api.fidel.uk/v1/programs/f19bfaec-c73a-4405-bbc2-fd75a3a9705a/locations"
content_type = "application/json"
key="sk_test_e16dafee-7e02-413c-b2f9-40a9e0b9729a"
headers = {'content-type': content_type,'fidel-key': key}

// json content of the request
data = {
    "address": "2 Soho Square", 
    "brandId": "fa360f66-a441-4788-89b5-83119ae10a22", 
    "city": "London", 
    "countryCode": "GBR",
    "postcode": "W1D 3PX",
    "metadata": {
      "customKey1": "customValue1",
      "customKey2": "customValue2"
    },
    "searchBy": {
    	"merchantIds": {
    		"visa": ["1234567","7654321"],
    		"mastercard": ["1234567","7654321"]
    	}
    }
}

// request specifications
r = requests.post(url = url, data = json.dumps(data), headers=headers)
r.json()
```

### PHP

```
<?php
// declare authentication key
$key = 'sk_test_e16dafee-7e02-413c-b2f9-40a9e0b9729a';

// declare data to send to the API
$postData = array(
    		'address' => '2 Soho Square',
    		'brandId' => 'fa360f66-a441-4788-89b5-83119ae10a22',
    		'city' => 'London',
    		'postcode' => 'W1D 3PX',
    		'metadata' => array(
			'customKey1' => 'customValue1',
			'customKey2' => 'customValue2',
			),
    		'searchBy' => array(
				'visa' => '10r39',
				'mastercard' => '10r39'
				)
			);

// context for the request
$context = stream_context_create(array(
    'http' => array(
        // https://api.fidel.uk/v1/programs/f19bfaec-c73a-4405-bbc2-fd75a3a9705a/locations.http.php
        'method' => 'POST',
        'header' => "Authorization: {$key}\r\n".
            "Content-Type: application/json\r\n",
        'content' => json_encode($postData)
    )
));

// Send the request
$response = file_get_contents('https://api.fidel.uk/v1/programs/f19bfaec-c73a-4405-bbc2-fd75a3a9705a/locations', FALSE, $context);

// Check for errors
if($response === FALSE){
    die('Error');
}

// Decode the response
$responseData = json_decode($response, TRUE);

// Print the date from the response
echo $responseData['published'];
```

### JavaScript

```
// set headers
http.setRequestHeader("Content-Type", "application/json");
http.setRequestHeader("key", "sk_test_e16dafee-7e02-413c-b2f9-40a9e0b9729a");

var params = {
    "address": "2 Soho Square",
    "brandId": "fa360f66-a441-4788-89b5-83119ae10a22",
    "city": "London",
    "countryCode": "GBR",
    "postcode": "W1D 3PX",
    "metadata": {
      "customKey1": "customValue1",
      "customKey2": "customValue2"
    },
    "searchBy": {
    "merchantIds": {
    "visa": ["1234567","7654321"],
    "mastercard": ["1234567","7654321"]
    }
    }
};

// send requests
http.send(JSON.stringify(params));
```