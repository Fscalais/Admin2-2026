FROM internetsystemsconsortium/bind9:9.18

# On copie juste les fichiers, l'image de base s'occupe du reste
COPY named.conf /etc/bind/named.conf
COPY m1-1.zone /etc/bind/m1-1.zone

RUN chown -R bind:bind /etc/bind/
# On NE MET PAS de CMD ni d'ENTRYPOINT ici
