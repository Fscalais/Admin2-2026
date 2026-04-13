FROM nginx:1.25

# On remplace la conf par défaut par la nôtre
COPY nginx.conf /etc/nginx/nginx.conf

# On crée les dossiers pour nos sites
RUN mkdir -p /var/www/html/www /var/www/html/blog
RUN apt-get update && apt-get install -y certbot python3-certbot-nginx
# On expose le port 80
EXPOSE 80
