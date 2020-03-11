###Packages OS requis

* `sudo apt update`
* `sudo apt install docker.io`
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod 755 /usr/local/bin/docker-compose`

activer le service docker sur l'os pour qu'il redémarre automatiquement:
`sudo systemctl enable docker`

Attention, il est nécessaire que l'utilisateur soit membre du groupe docker pour pouvoir avoir acces aux commandes docker, dans le cas contraire toutes les commandes doivent être préfixées de **sudo**

a partir de maintenant la commande `docker ps` doit produire un résultat.

