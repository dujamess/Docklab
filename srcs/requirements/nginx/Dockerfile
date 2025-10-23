FROM	debian:bullseye

RUN		apt update -y && \
		apt install  -y nginx openssl && \
		mkdir -p /etc/nginx/ssl  /var/run/nginx

RUN 	openssl req -x509 -nodes \
		-keyout /etc/nginx/ssl/inception.key \
		-out /etc/nginx/ssl/inception.crt \
		-subj "/C=MA/ST=BG/L=1337/O=42/OU=42/CN=khmessah.42.fr/UID=khmessah"

COPY	conf/nginx.conf /etc/nginx/nginx.conf

EXPOSE	443

CMD		["nginx", "-g", "daemon off;"]