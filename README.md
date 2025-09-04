## Lokales Testen
```bash
docker build -t my-nginx-server .
docker run -d -p 8080:80 my-nginx-server
```

## Anpassen
Wenn die App nicht im Haupt-Verzeichnis liegt, den Basis-Pfad der App anpassen:
`COPY files /usr/share/nginx/html/path/to/app`
