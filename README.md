# SSS2026
# Strumenti di Sviluppo Software (SSS2026)

Repository contenente le esercitazioni e i laboratori del corso di **Strumenti di Sviluppo Software** (Università di Genova - DIBRIS).

## Struttura del Repository

* `lab-docker-nginx/`: Deploy locale di un web server **Nginx** (`nginx:alpine`) containerizzato con pagina di login dinamica.

---

## Lab: Webserver Nginx con Docker

### 1. Build e Avvio in Locale
Spostarsi nella cartella dell'esercitazione, compilare l'immagine e avviare il container:

```bash
cd lab-docker-nginx
docker build -t mio-sito:v1.0 .
docker run -d --name web-test -p 8080:80 mio-sito:v1.0