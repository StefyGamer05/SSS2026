# Immagine di base leggera con Nginx
FROM nginx:alpine

# Imposta la cartella di lavoro predefinita di Nginx
WORKDIR /usr/share/nginx/html

# Copia i file HTML locali dentro il container
COPY index.html .

# Documenta la porta standard HTTP
EXPOSE 80