# NGINX BASED CDN 
You can see the general flow of my Nginx based CDN in the diagram below.
![NGNX_based-cdn](https://github.com/user-attachments/assets/3931980e-81e7-401b-985d-34bbb12dc5b9)


## General Information
I implemented the entire project on Google Cloud. I set up an origin server to store the images. For this, I created a Compute Engine on Google Cloud and installed Nginx on it. I installed nginx-reverse-proxy servers using custom OpenResty image and imgproxy service on Google Kubernetes Engine (GKE).
## Nginx Reverse Proxy Configuration
Nginx reverse proxy works by forwarding client requests to a backend server. When a client sends a request to Nginx, it redirects the request to a backend server (origin server) and sends the response back to the client. To configure Nginx as a reverse proxy, some Nginx settings need to be made. The settings I used are as follows:
```
proxy_pass $signed_url; 
proxy_set_header Host $host; 
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
proxy_set_header X-Forwarded-Proto $scheme;
```

Let’s explain each of them:

_proxy_pass $signed_url:_ Redirects the incoming request to $signed_url.

_proxy_set_header Host:_ Sets the Host header in requests. $host carries the original Host value sent by the client to Nginx. This is used to forward the Host header from the proxy to the origin server. For example, when a request to example.com comes in, the Host will be set as Host: example.com. This ensures that the destination server selects the correct virtual server.

_proxy_set_header X-Real-IP:_ This header sends the real IP address of the client (i.e., the $remote_addr value) to the target server. This allows the backend server to know the true source of the request (the client's IP address).

_proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for:_ This header is used to pass along the client’s original IP address, even when requests pass through a proxy (like Nginx). It adds the client’s IP address to a list of forwarded addresses, allowing the backend server to track the actual source of the request. Each proxy in the chain adds its own address to this list, so the backend can see all the addresses the request passed through.

_proxy_set_header X-Forwarded-Proto $scheme:_ This header tells the backend server whether the request was made over HTTP or HTTPS. The $scheme variable automatically sets it to either http or https, depending on the protocol used by the client to connect to Nginx. It helps the backend server understand which protocol was used, especially when handling redirects or secure connections.

With these settings, requests that match the regex in the following location block will be forwarded to the origin server through the reverse proxy.

To enable external access to the Nginx reverse proxy, I created a load balancer service. This load balancer distributes the requests to the Nginx reverse proxy servers. Therefore, the requests are made through the load balancer. Below is the location block:
```
location ~* /resize/(\d+)x(\d+)/(.+\.(jpg|jpeg|png|gif))$ {
   some configurations and code
...
}
```
Requests that match this regex format will be forwarded to the origin server. Let's take a look at a request example:
`http://34.57.154.255/resize/1000x100/myimage.jpg`
Here, "34.57.154.255" is the IP address of the load balancer. The request asks for the image myimage.jpg to be resized to 1000x100 dimensions.

Caching Mechanism
There are some configuration options in Nginx for caching mechanism. Below are configuration options that i used in this project:
`proxy_cache_path /usr/local/openresty/nginx/cache levels=1:2 keys_zone=my_cache:10m max_size=1g inactive=60m use_temp_path=off;`
```
proxy_cache my_cache;
proxy_cache_key $host$request_uri;
proxy_cache_lock on;
add_header X-Cache-Status $upstream_cache_status;
expires 1d;
```


_/usr/local/openresty/nginx/cache:_ Directory where cached data is stored.

_levels=1:2:_ Defines the directory structure for storing cache files (e.g., subdirectories for easier file management).

_keys_zone=my_cache:10m:_ Creates a cache zone named my_cache with 10MB of shared memory for storing metadata about cached items.

_max_size=1g:_ Limits the cache size to 1GB.

_inactive=60m:_ Cache items that haven't been accessed for 60 minutes will be removed.

_use_temp_path=off:_ Directs temporary files to be created in the same directory as the cache to avoid extra disk I/O.

_proxy_cache my_cache;_ Uses the cache zone named my_cache for caching responses.

_add_header X-Cache-Status $upstream_cache_status;_ Adds a header named X-Cache-Status to responses, showing the cache status to help understand if the response was served from the cache or fetched fresh.

_expires 1d;:_ Sets the cache expiry time for responses to one day. After this time, the response is considered stale unless it is refreshed.

_proxy_cache_key $host$request_uri;_ Defines the cache key, which is a unique identifier for cached responses based on the combination of the host and request URI.

_proxy_cache_lock on;_: Prevents multiple requests for the same resource from being sent to the upstream server simultaneously. Instead, one request fetches the response while others wait for the cache to be populated.


## OpenResty Configuration for Image Resizing with imgproxy

This configuration uses OpenResty (Nginx) to handle image resizing requests and generate secure imgproxy URLs. It defines an Nginx ConfigMap in Kubernetes, allowing dynamic image resizing by creating signed URLs for imgproxy.

## Nginx Configuration

**General Settings**

```
worker_processes auto;
worker_rlimit_nofile 100480;
```

_worker_processes auto;: _Automatically sets the number of worker processes based on the number of available CPU cores.

_worker_rlimit_nofile 100480;:_ Sets the maximum number of open files for the workers.


**Event Settings**

```
events {
    worker_connections 4096;
    multi_accept on;
}
```

_worker_connections 4096;:_ Sets the maximum number of connections per worker.

_multi_accept on;:_ Allows a worker to accept multiple connections at once.

**HTTP Block Configuration**

```
http {
    resolver kube-dns.kube-system.svc.cluster.local valid=30s;
    include mime.types;
    default_type application/octet-stream;
    proxy_cache_path /usr/local/openresty/nginx/cache levels=1:2 keys_zone=my_cache:10m max_size=1g inactive=60m use_temp_path=off;
```
_resolver:_ Specifies a DNS resolver to resolve hostnames.

_proxy_cache_path:_ Configures the caching mechanism for responses with specified parameters like cache size and inactive timeout.

**Server and Location Block**

```
server {
    listen 80;
    location ~* /resize/(\d+)x(\d+)/(.+\.(jpg|jpeg|png|gif))$ {
        set $width $1;
        set $height $2;
        set $image $3;
```
_Listening Port:_ The server listens on port 80 for incoming requests.

_Regex Matching for URLs:_ Matches URLs of the form /resize/{width}x{height}/{image} to extract width, height, and image name.

## Lua Scripting for Signed URL Generation

The Lua script inside the rewrite_by_lua_block handles generating a signed URL for imgproxy. The purpose of this script is to securely generate URLs for image resizing requests by verifying and signing parameters like image dimensions. This helps ensure that only valid requests are processed by imgproxy.

```
rewrite_by_lua_block {
    ngx.header.content_type = 'text/plain'
    local width = ngx.var.width
    local width_int = tonumber(width)
    local height = ngx.var.height
    local height_int = tonumber(height)
    local image = ngx.var.image
    local hmac = require "resty.hmac"

    if not width_int or not height_int or width_int < 10 or width_int > 2000 or height_int < 10 or height_int > 2000 then
       ngx.status = ngx.HTTP_BAD_REQUEST
       ngx.say("Invalid width or height. Width and height must be between 10 and 2000.")
       ngx.exit(ngx.HTTP_BAD_REQUEST)
    end

    local imgproxy_server = "http://34.45.174.76:8080"
    local processing_options = "rs:fit:" .. width .. ":" .. height
    local origin_url = "http://35.225.204.145/images/" .. image

    local key = "secret"
    local salt = "hello"

    if not key or not salt then
        error("Base64 decoding failed for key or salt")
    end

    local base64_encoded_url = ngx.encode_base64(origin_url):gsub("=", ""):gsub("+", "-"):gsub("/", "_")
    local string_to_sign = salt .. "/" .. processing_options .. "/" .. base64_encoded_url

    local hm = hmac:new(key, hmac.ALGOS.SHA256)
    hm:update(string_to_sign)

    local signature = hm:final()
    local signature_base64 = ngx.encode_base64(signature):gsub("=", ""):gsub("+", "-"):gsub("/", "_")
    local signed_url = string.format("%s/%s/%s/%s", imgproxy_server, signature_base64, processing_options, base64_encoded_url)
    ngx.var.signed_url = signed_url
}
```

**Summary**

The Lua code dynamically generates a signed URL for each image resizing request, ensuring secure and valid requests. It checks for valid dimensions, constructs the necessary URL parameters, signs the URL using HMAC, and creates a final signed URL that imgproxy can safely process. This protects the service from unauthorized or invalid resizing requests.

## Flow of Signature Generation and Request Handling

1.Receive the Request:
  * A request is made to resize an image. Example URL:http://34.45.174.76:8080/resize/300x200/myimages.jpg
  * This request contains:Width: 300 Height: 200 Image name: myimages.jpg

2.Extract and Validate Parameters:
* Extract the width, height, and image name from the URL.
* Check if the width and height are within allowed ranges (e.g., 10 to 2000 pixels).
* If valid, continue to the next step.

3.Build the Original URL and Resizing Options:
* Construct the original image URL: http://35.225.204.145/images/myimages.jpg
* Define resizing options, e.g., rs:fit:300:200 (fit the image to 300x200 pixels).

4.Encode the Original URL:
* Convert the original URL to a URL-safe Base64 string.

5.Create the String to Sign:
* Combine the salt (test), resizing options, and encoded URL into a single string: test/rs:fit:300:200/{encoded_url}

6.Generate the Signature:
* Use the key (secret_key) to create a hash (HMAC) of the string to sign.
* This creates a unique signature that secures the request.

7.Encode the Signature:
* Convert the hash to a URL-safe Base64 string for use in the final URL.

8.Build the Final Signed URL:
* Combine the imgproxy server address, the signature, resizing options, and the encoded URL to create a signed URL.
* Example final URL: http://imgproxy-server/{signature}/rs:fit:300:200/{encoded_url}

9.Use the Signed URL:
* The signed URL is sent to imgproxy for image processing.
* If the signature is valid, imgproxy resizes the image as requested. If not, the request is rejected.


## Locust Load Testing Script Documentation

This script is used for load testing an image resizing service with Locust. The script defines a Locust user class that simulates multiple users making requests to resize an image using a web server. The main goal is to generate traffic and measure the performance of the service under different loads.


```
from locust import HttpUser, task, between
import random

class ImageResizeUser(HttpUser):
    wait_time = between(0.01, 0.05)  # Wait time between requests (between 0.01 and 0.05 seconds)

    @task
    def resize_image(self):
        image_name = "myimage.jpg"  # Name of the image to be used
        dimensions = self.generate_random_dimensions()
        url = f"http://34.57.154.255/resize/{dimensions}/{image_name}"

        with self.client.get(url, catch_response=True) as response:
            # Evaluate the response of the request if response.status_code == 200:
                cache_status = response.headers.get("X-Cache-Status", "N/A")
                response.success()
                # print(f"URL: {url} | Status: {response.status_code} | Cache: {cache_status}")
            else:
                response.failure(f"Request failed with status {response.status_code}")

    def generate_random_dimensions(self):
        width = random.randint(1, 10) * 100  # Width ranging between 1 and 10 (multiples of 100)
        height = random.randint(1, 10) * 100  # Height ranging between 1 and 10 (multiples of 100)
        return f"{width}x{height}"

# To start the test, run the following command in the terminal:
# locust -f your_script.py --host=http://34.57.154.255

```

The Master-Worker mode in Locust is used to run load tests on multiple machines to simulate many users at the same time. This helps when you want to test with a lot of users, which a single machine might not be able to handle because of limits on CPU or memory. Here’s how it works and how you can use it


```
Run the Master Node:
python -m locust -f test.py --host=http://34.57.154.255 –master

Run Worker Nodes:
python -m locust -f test.py --host=http://34.57.154.255 –worker

```

![WhatsApp Image 2024-11-07 at 23 57 33](https://github.com/user-attachments/assets/0d5b63b3-eca0-42d3-be10-6b4ca84e83b8)

**Note:** When we run tests locally, we might not get completely accurate results because our local machine has limited CPU, memory, and network resources. This means that when we try to simulate a large number of users, the machine can struggle, and it may not reflect real-world performance accurately. Load testing involves many concurrent users sending requests, and these hardware limits can slow things down or lead to missed requests. To get more realistic results, it's better to distribute the load across multiple machines, which gives a more accurate view of how the system performs under heavy traffic.

## Rate Limiting 
Below configuration define a zone with a rate limit of 10 requests per second per IP.
```
http { 
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
}
```

We can use this zone as below in the location block:
```
location ~* /resize/(\d+)x(\d+)/(.+\.(jpg|jpeg|png|gif))$ {
   limit_req zone=one burst=20 nodelay
...
}
```
_zone=one:_ Specifies the zone defined earlier.

_burst=20:_ Allows for bursts of up to 20 requests at once. This can accommodate short traffic spikes.

_nodelay:_ Ensures requests in the burst pool are processed immediately instead of being delayed.


## Horizontal Scaling
I used cluster autoscaling on Google Cloud for the horizontal scaling of the cluster. For the pods, I used Kubernetes' HPA component. This service increases the number of replicas if the CPU usage of the Nginx pods exceeds 80%. You can view the related configuration in the repository.

Note: I wasn't able to complete the parts for automatic deployment of the project and monitoring metrics with Grafana and Prometheus.
