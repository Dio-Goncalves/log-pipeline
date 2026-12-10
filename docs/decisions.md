# Nginx vs Apache, which one fits best?
Considering that this project is centered around a log analyzer that parses through logs in the **combined log format**. To generate those logs, I needed a web server and it was clear that when hosting a web server, the choice was between Nginx and Apache, the two most widely used ones.

In this case, one or the other didn't matter all that much since all that was needed was to have a server up and running to simulate traffic and generate logs. There was no need to serve a lot of content or handle high-traffic. 

In the end, Nginx was chosen due to:
 - More streamlined configuration style;
 - It defaults to the combined log format mentioned previously, so no format configuration is needed. Apache may need setting up since it has various log formats;
 - Nginx has a small footprint in containers and the most common choice in container setups. This fits a Docker Compose setup and would still matter if the project scales.


# Why Docker Compose?
This project was created to explore and learn new technologies and since I have an interest in DevOps, containerizing it was a natural choice. It also means the analyzer runs without installing Python or any dependencies on the host and the setup is reproducible on any machine. Having studied Docker recently, I wanted to dive deeper into it and build something of my own with several containers, hence the use of Docker Compose.

This tool was developed to help define and share multi-container applications. By creating a YAML file, we can define the services and with a single command, we can boot up everything with `docker compose up` or tear it all down with `docker compose down`.

In this project, it connects the web server and the analyzer through a shared volume, so the logs one container writes are the logs the other reads.