make the A record in AWS Route53

set the URL in your sphinx-swarm .env file
NAV_BOLTWALL_SHARED_HOST=x.sphinx.chat

Also, ensure you update the `/vol/stack/config.yaml` file with the new URL. You can do that by running the command below and adding a new field to the config

`sudo vi $HOME/vol/stack/config.yaml`

The new field to be added

`custom_2b_domain: x.sphinx.chat`

restart the services (make sure you have latest master sphinx-swarm repo)
./stop.sh boltwall
./stop.sh navfiber
./restart-second-brain.sh