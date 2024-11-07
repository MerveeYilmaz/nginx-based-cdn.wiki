# NGINX BASED CDN 

## # General Information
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



