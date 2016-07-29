# Minimal Ubuntu Setup

Getting `msgboard` to run in Ubuntu is very simple!

  1. `sudo apt install redis-server`
  2. `sudo service redis-server start`
  3. `pip install -r requirements/base.txt`
  3. `gunicorn msgboard.msg:app --worker-class gevent --bind localhost:5000`
