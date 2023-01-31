Run a broker:

```sh
 docker run -d --name emqx -p 18083:18083 -p 1883:1883 emqx:latest
```

Then run a shell to add a user in the browser:

```sh
docker exec -it emqx baash
$ emqx ctl admins add zook zorkzork1 Zonk
```

Admin the server <http://localhost:18083/?#/login?to=/subscriptions/topics>.

Download a client from [here](https://mqttx.app/). Connect to the server and subscribe to a topic to listen to what Vector is pushing.