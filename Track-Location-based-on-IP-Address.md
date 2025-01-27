# Disclaimer : please do not misuse these codes for malicious purposes! These codes are published for educational purposes only.


# Goal : track location using IP Address with python

## Import Library
```python
import requests
```
This line imports the requests library, which is used to send HTTP requests

## Pinging IP Response
```python
ip_ping = requests.get("http://ip-api.com/json/")
```
This line sends a GET request to the ip-api geolocation API to retrieve the geolocation data of the current IP address. 
The response is stored in the ip_ping variable.

## Extracting IP Information
```python
ip_info = requests.get("http://ip-api.com/json/apple.com").json()
```
This line sends a GET request to the ip-api geolocation API to retrieve the geolocation data of the IP address associated with apple.com. 
The response is stored in the ip_info variable, which is a Python dictionary.

## Printing IP Info
```python
print("Country: ", ip_info['country'],"\nRegion: ", ip_info['regionName'],
      "\nCity: ", ip_info['city'], "\nZip: ", ip_info['zip'],
      "\nLatitude: ", ip_info['lat'], "\nLogitude: ", ip_info['lon'])
```
Prints the geolocation data of the IP address, including the country, region, city, zip code, latitude, and longitude.

## Multiple IP Tracing
```python
ip_ping = requests.post("http://ip-api.com/batch", json=[
    {"query": "217.138.201.92"},
    {"query": "217.146.82.84"},
    {"query": "92.119.177.20"}
]).json()
```
This line sends a POST request to the ip-api geolocation API to retrieve the geolocation data of multiple IP addresses. 
The IP addresses are passed in a JSON list, and the response is stored in the ip_ping variable.

## Looping through IP Info
```python
for ip_info in ip_ping:
    print("Country: ", ip_info['country'],"\nRegion: ", ip_info['regionName'],
      "\nCity: ", ip_info['city'], "\nZip: ", ip_info['zip'],
      "\nLatitude: ", ip_info['lat'], "\nLogitude: ", ip_info['lon'])
    print("\n")
```
Loops through the geolocation data of each IP address and prints the information.

## API Documentation
* The ip-api geolocation API provides a free tier with limited requests per day.
* The API returns geolocation data in JSON format.
* The API supports both GET and POST requests.

# Source youtube : click [here](https://youtu.be/hKpHyEsnRCw?si=MWFWwbgAc4CLCW9f)