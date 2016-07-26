# Setup in Ubuntu

Getting things up and running in Ubuntu is easy!

  1. `sudo apt install redis-server`
  2. `sudo service redis-server start`

Launching the service:

`gunicorn msgboard.msg:app --worker-class gevent --bind localhost:5000`

## Advance Deployment
