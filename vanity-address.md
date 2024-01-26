make the A record in AWS Route53

set the URL in your sphinx-swarm .env file
NAV_BOLTWALL_SHARED_HOST=x.sphinx.chat

restart the services (make sure you have latest master sphinx-swarm repo)
./stop.sh boltwall
./stop.sh navfiber
./restart-second-brain.sh