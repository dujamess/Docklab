FROM debian:bullseye

RUN apt update -y && \
    apt install -y python3 && \
    apt clean && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /var/www/html && \
    chown -R www-data:www-data /var/www/html

COPY index.html /var/www/html

WORKDIR /var/www/html

EXPOSE 3000

CMD ["python3", "-m", "http.server", "3000"]