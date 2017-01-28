* Log in as `root`
* `./letsencrypt/certbot-auto renew`

Caveat: for the discourse server nginx needs to be stopped and started for now:

```
service nginx stop
./letsencrypt/certbot-auto renew
service nginx start
```