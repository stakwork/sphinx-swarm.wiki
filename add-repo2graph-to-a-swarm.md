Add repo2graph service to swarm config:

`sudo vi $HOME/vol/stack/config.yaml`

```
- place: Internal
  type: Repo2Graph
  name: repo2graph
  version: latest
  port: '3355'
  host: repo2graph.swarm572244.sphinx.chat
  links:
  - neo4j
  - boltwall
```

But change `572244` to the swarm vanity address

Then restart the swarm

`./restart-second-brain.sh`