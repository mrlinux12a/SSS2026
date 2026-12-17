# Immagine base leggera con Nginx
FROM nginx:alpine

# Rimuove la configurazione di default di Nginx
RUN rm /etc/nginx/conf.d/default.conf

# Copia tutti i tuoi file .conf dalla cartella locale sites/ dentro Nginx
COPY ./sites/*.conf /etc/nginx/conf.d/

# Espone la porta 80
EXPOSE 80

# Avvia Nginx in primo piano (indispensabile per Docker)
CMD ["nginx", "-g", "daemon off;"]