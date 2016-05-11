@gregkare: "I'm using a packaged version (from packager.io) for the RS forums"

```bash
apt-get update
apt-get install discourse && discourse run rake db:migrate && discourse run rake assets:precompile && service discourse restart
```

The update might eat too much memory, so one has to stop the service first:

```
service discourse stop
```