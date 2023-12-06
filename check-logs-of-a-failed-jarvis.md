enter a sudo shell:

`sudo -s`

set jarvis id:

`JARVIS_ID=$(docker inspect --format="{{.Id}}" jarvis.sphinx)`

open the file:

`vi /var/lib/docker/containers/$JARVIS_ID/$JARVIS_ID-json.log`