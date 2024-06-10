ssh into swarm

cd sphinx-swarm

`git pull origin master`

`sudo vi $HOME/vol/stack/config.yaml`

set a random string in boltwall image `stakwork_secret`

save and quit

`./stop.sh boltwall`

`./restart-second-brain.sh`