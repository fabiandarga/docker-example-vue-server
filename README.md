## Lokales Testen
```bash
docker build -t my-nginx-server .
docker run -d -p 8080:80 my-nginx-server
```

## Anpassen
Den Basis-Pfad der App anpassen:
COPY files/* /usr/share/nginx/html/
