Nginx-Redirector
This is a simple Nginx instance, which listens on port 80 and redirects all requests to the loadbalancer on the given host with a 307 redirect, in order to keep the request method. One instance of this container is running on each host serving the MySigrid app. The mysql secret can be found in Rancher under Infrastructure.
Ports: 80
This is using the custom docker image: gcr.io/complete-axis-160712/redirector
Php
This is the containers running the MySigrid app. It is run twice on each of the hosts dedicated to serving the app. These have links to mysql-rw and mysql-ro. They also have a docker secret mounted in them, which is containing the DB password.
This is using the custom docker image: gcr.io/complete-axis-160712/prod
RabbitMQ
This is RabbitMQ instance, using the rabbitmq:3-management docker image.
This container has its webapp port 15672 exposed in rancher, but has a firewall running set up in DigitalOcean blocking this. Usually the management app is used to check if the containers are registering as expected. To reach the app, a SSH tunnel is used.
