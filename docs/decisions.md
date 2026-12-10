# Nginx vs Apache, which one fits best?
Considering that this project is centered around a log analyzer that parses through logs in the **combined log format**. To generate those logs, I needed a web server and it was clear that when hosting a web server, the choice was between Nginx and Apache, the two most widely used ones.

In this case, one or the other didn't matter all that much since all that was needed was to have a server up and running to simulate traffic and generate logs. There was no need to serve a lot of content or handle high-traffic. 

In the end, Nginx was chosen due to:
 - More streamlined configuration style;
 - It defaults to the combined log format mentioned previously, so no format configuration is needed. Apache may need setting up since it has various log formats;
 - Nginx has a small footprint in containers. Nginx images are small and the most common choice in container setups.