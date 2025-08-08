# Swarm38

### Error

Swarm server became inaccessible. CPU usage spiked to 100%, but the exact service causing the issue could not be identified.

### Fix

Gonzalo restarted the EC2 instance, restoring normal operation.

# **Whinx-test**

### **Error**

After updating the `whinx-test` swarm to use **port-based SSL**, the swarm server became inaccessible, returning a `404` error.

### **Fix**

Verify and apply all configurations required for port-based SSL.

### Steps to Resolve

1. Set the correct `HOST` value

   * Choose the appropriate host: `swarm41.sphinx.chat` **or** `whinx-test.sphinx.chat`.
   * For this case, `HOST` was updated to `whinx-test.sphinx.chat` (previously `swarm41.sphinx.chat`).

2. Update `vol/stack/config.yml`

   * Change the `host` value to the one selected above.
   * In the `nodes` array, ensure no node uses the old host value.

     * Example: Change `boltwall.swarm41.sphinx.chat` → `boltwall.whinx-test.sphinx.chat`.
     * Apply the same update to all nodes with the old format.

3. **Ensure Redis is listed in `nodes` array**

   * If missing, add the following entry:

     ```yaml
     - place: Internal
       type: Redis
       name: redis
       version: latest
       http_port: '6379'
       links: []
       host: null
     ```

4. **If you added the above, go to the Jarvis node and add redis as it link:**

   * Before adding Redis, Jarvis links will be something like this:

     ```yaml
     - neo4j
     - elastic
     - boltwall
     ```
   * After:

     ```yaml
     - neo4j
     - elastic
     - boltwall
     - redis
     ```

5. Restart containers

   * Stop and remove all containers.

6. Restart the swarm

   * Ensure you are in the `sphinx-swarm` directory.
   * Run:

     ```bash
     ./restart-second-brain-2.sh
     ```
