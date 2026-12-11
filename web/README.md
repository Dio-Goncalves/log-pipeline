# About nginx.conf
```
server {
	listen 80;
	root /usr/share/nginx/html;
	access_log /var/log/nginx-shared/access.log combined;
}
```

On the nginx configuration file, we start by defining one virtual website that nginx will answer for with the `server {}` block.

Then, inside the aforementioned block we tell the server which port it has to listen to, in this case port 80. This refers to the port *inside* the container, the `80` on the right side of `"8080:80"` in the `compose.yaml` file. Docker forwards the host machine's port 8080 to the container port 80. 

The next line, `root /usr/share/nginx/html;`, sets the folder nginx serves files from. Suppose someone makes a request for `/info.html`, that would map to `/usr/share/nginx/html/info.html`, meanwhile a request for `/`, would map to `index.html`, since nginx looks for `index.html` by default. The `compose.yaml` file mounts `./web/site` at that path via bind volume with `./web/site:/usr/share/nginx/html:ro`, so the contents of `/web/site/index.html` are what gets served.

Finally the last line, regarding the logs, simply tells the server to write every request in combined format to the `logs` named volume, mounted in the analyzer container as `/logs`, which is where `access.log` is read from.

## How this file reaches the container
This config file is passed onto the container via the bind mount setup in the `compose.yaml` file with `./web/nginx.conf:/etc/nginx/conf.d/default.conf:ro`. The file is mounted at `/etc/nginx/conf.d/default.conf` because the official nginx image includes every `.conf` file in that folder and this replaces the stock server block.

