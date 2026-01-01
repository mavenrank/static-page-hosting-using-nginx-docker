# Static Page Hosting Using Nginx Docker

## What is Nginx?

Nginx is a high-performance, open-source web server and reverse proxy server. It is designed to handle a large number of concurrent connections efficiently, making it ideal for serving static content, load balancing, and acting as a reverse proxy for dynamic applications.

## What is a Web Server?

A web server is a software application that serves web pages and other content to clients over the internet or a local network. It processes HTTP requests from web browsers and responds with the requested resources, such as HTML files, images, or data. Web servers can handle static content (files that don't change) or dynamic content (generated on the fly). Examples include Apache, Nginx, and IIS.

## What is a Single Page Application (SPA)?

A Single Page Application (SPA) is a type of web application that loads a single HTML page and dynamically updates the content as the user interacts with it, without requiring full page reloads. SPAs use JavaScript frameworks like React, Angular, or Vue.js to manage the user interface and handle routing on the client side. This provides a smoother, more app-like user experience compared to traditional multi-page websites.

## What is Hosting?

Hosting refers to the service of providing storage space and access for websites or applications on a server connected to the internet. Web hosting allows individuals and organizations to make their websites accessible online. There are various types of hosting, including shared hosting, dedicated hosting, VPS (Virtual Private Server), and cloud hosting. In this context, we're simulating hosting by running a local server using Docker.

## What is Docker?

Docker is an open-source platform that enables developers to build, ship, and run applications inside lightweight, portable containers. Containers package an application and its dependencies into a standardized unit, ensuring it runs consistently across different environments. This makes it easy to deploy and manage applications without worrying about underlying system differences.

### How Nginx Can Be Used for Single Page Hosting

Single-page applications (SPAs) are web applications that load a single HTML page and dynamically update content as the user interacts with the app. Nginx is well-suited for hosting SPAs because:

-   **Static File Serving**: Nginx excels at serving static files (HTML, CSS, JavaScript) quickly and efficiently.
-   **Routing and Rewrites**: It can handle client-side routing by serving the main `index.html` file for all routes, allowing the SPA's JavaScript to manage navigation.
-   **Performance**: Low resource usage and high concurrency make it perfect for hosting SPAs without the overhead of a full application server.
-   **Security**: Built-in features like rate limiting, SSL/TLS termination, and access controls enhance security.
-   **Scalability**: Easy to scale horizontally and integrate with containerization tools like Docker.

In this guide, we'll use Nginx in a Docker container to host a simple static website, simulating a server environment.

## Port Forwarding and Extending to DNS and Nameservers

### Port Forwarding

Port forwarding is a networking technique that allows external devices on the internet to access services running on your local network. In our setup, the Nginx container is running on port 8080 inside the Docker environment, mapped to port 8080 on your host machine. To make this accessible from the internet, you would configure your router to forward incoming traffic on port 8080 to your local machine's IP address and port 8080.

This is useful for exposing local development servers or home-hosted services to the public. However, be cautious as it can introduce security risks; always use firewalls, SSL/TLS, and consider using non-standard ports to reduce exposure.

**Flow Example:**

```
Internet User -> Router (Port Forwarding: External 8080 -> Internal IP:8080) -> Host Machine:8080 -> Nginx Docker Container:8080
```

### Extending to DNS and Nameservers

Once port forwarding is set up, you can extend this to use a custom domain name instead of an IP address. Domain Name System (DNS) translates human-readable domain names (like example.com) into IP addresses that computers use to locate services.

To set this up, follow these three steps:

1. **Register a Domain**: Purchase a domain name from a registrar (e.g., GoDaddy, Namecheap). This gives you ownership and control over the domain.

2. **Configure DNS Records**: In your DNS settings (via the registrar or a DNS provider), add an A record pointing your domain (e.g., www.example.com or example.com) to your public IP address. This tells DNS where to direct traffic.

3. **Update Nameservers**: Set the nameservers for your domain to those provided by your DNS provider (e.g., Cloudflare's ns1.cloudflare.com). Nameservers are the servers that respond to DNS queries, ensuring your domain resolves correctly.

By combining port forwarding with DNS configuration, you can host your static website publicly under a custom domain, making it accessible via a URL like `http://yourdomain.com:8080` instead of an IP address. For production, consider using cloud hosting services that handle these aspects automatically.

## Prerequisites

-   Docker installed on your system.
-   Basic knowledge of terminal commands.

## Steps to Simulate a Server

We'll create a directory structure and use Docker to run an Nginx container that serves static content from a local directory.

1. **Create a Docker Directory**:

    ```
    $ mkdir Docker
    $ cd Docker/
    ```

2. **Create a Subdirectory for the Static Website**:

    ```
    $ mkdir static_website
    $ cd static_website/
    ```

3. **Run the Nginx Docker Container**:
   This command runs an Nginx container in detached mode, mapping port 80 on the host to port 80 in the container, and mounting the local `./content` directory to `/usr/share/nginx/html` inside the container as read-only.

    ```
    $ docker run --name static-website -p 80:80 -v ./content:/usr/share/nginx/html:ro -d nginx
    ```

    Output (example):

    ```
    latest: Pulling from library/nginx
    d6799cf0ce70: Pull complete
    02d7611c4eae: Pull complete
    99ae2d6d05ef: Pull complete
    35df28ad1026: Pull complete
    d03ca78f31fe: Pull complete
    a2b008488679: Pull complete
    dcea87ab9c4a: Pull complete
    Digest: sha256:ca871a86d45a3ec6864dc45f014b11fe626145569ef0e74deaffc95a3b15b430
    Status: Downloaded newer image for nginx:latest
    <container_id>
    ```

4. **Verify the Directory Structure**:

    ```
    $ ls
    content
    ```

5. **Navigate to the Content Directory**:

    ```
    $ cd content/
    ```

6. **Check if the Container is Running**:

    ```
    $ docker ps | grep static-website
    <container_id>   nginx     "/docker-entrypoint.…"   <time> ago   Up <time>   0.0.0.0:80->80/tcp, [::]:80->80/tcp   static-website
    ```

7. **Find Your Local IP Address** (for accessing the site):

    ```
    $ ip addr | grep inet
    ```

    Look for your local IP (e.g., something like 192.168.x.x on your network interface).

8. **Create or Edit the Index File**:
   Use your preferred text editor to create or edit `index.html` in the `content` directory.

    ```
    $ sudo nano index.html
    ```

    Add some basic HTML content, for example:

    ```html
    <!DOCTYPE html>
    <html>
        <head>
            <title>My Static Website</title>
        </head>
        <body>
            <h1>Hello, World!</h1>
            <p>This is a static page hosted using Nginx in Docker.</p>
        </body>
    </html>
    ```

9. **View the Container Logs**:
    ```
    $ docker logs static-website -f
    ```
    Output (example):
    ```
    /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
    /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
    /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
    10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
    10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
    /docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
    /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
    /docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
    /docker-entrypoint.sh: Configuration complete; ready for start up
    <date> [notice] 1#1: using the "epoll" event method
    <date> [notice] 1#1: nginx/<version>
    <date> [notice] 1#1: built by gcc <version>
    <date> [notice] 1#1: OS: Linux <kernel>
    <date> [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
    <date> [notice] 1#1: start worker processes
    <date> [notice] 1#1: start worker process <pid>
    ...
    <date> [error] <pid>#<pid>: *1 directory index of "/usr/share/nginx/html/" is forbidden, client: <client_ip>, server: localhost, request: "GET / HTTP/1.1", host: "<host>"
    <client_ip> - - [<date>] "GET / HTTP/1.1" 403 153 "-" "<user_agent>" "-"
    <date> [error] <pid>#<pid>: *1 open() "/usr/share/nginx/html/favicon.ico" failed (2: No such file or directory), client: <client_ip>, server: localhost, request: "GET /favicon.ico HTTP/1.1", host: "<host>", referrer: "http://<host>/"
    <client_ip> - - [<date>] "GET /favicon.ico HTTP/1.1" 404 153 "http://<host>/" "<user_agent>" "-"
    <client_ip> - - [<date>] "GET / HTTP/1.1" 200 35 "-" "<user_agent>" "-"
    ```
    The logs show Nginx starting up and handling requests. Initially, it might return a 403 error if no index file exists, but after adding `index.html`, it should serve the page successfully (200 status).

## Accessing the Website

Once the container is running and you've added content to `index.html`, open a web browser and navigate to `http://localhost` or `http://<your-local-ip>`. You should see your static website.

## Cleanup

To stop and remove the container:

```
$ docker stop static-website
$ docker rm static-website
```

This guide demonstrates a basic setup for hosting static pages using Nginx in Docker. For production use, consider adding SSL, custom Nginx configurations, and proper security measures.
