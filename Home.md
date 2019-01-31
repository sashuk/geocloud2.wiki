Welcome to the geocloud2 wiki!

## Development snippets

```
[admin@rsdemo gc2]$ cd /home/admin/dockerfiles/docker-compose/local/gc2
[admin@rsdemo gc2]$ sudo /usr/local/bin/docker-compose up

// Shell access to the container
[admin@rsdemo gc2]$ sudo docker exec -it gc2_gc2core_1 /bin/bash

// Delete all
[admin@rsdemo gc2]$ sudo docker system prune -a
```