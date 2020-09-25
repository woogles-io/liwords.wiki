**Front-end:**
- Set up a Cloudfront distribution; see `aws` folder

**Redis:**
- Basically followed the instructions here: https://redis.io/topics/quickstart to install, near the bottom, except for the init script. 
- Used similar init script to NATS server (See below)
- `daemonize` must be set to `no` for this script to work

**PGSQL:**
- Instructions: https://dailyscrawl.com/how-to-install-postgresql-on-amazon-linux-2/
- the pg dir: /var/lib/pgsql/data/pg_hba.conf etc


**NATS server:**

- Downloaded and unzipped to /usr/bin from Github
- Followed these instructions to set up server on boot: https://help.skysilk.com/support/solutions/articles/9000162390--basic-how-to-start-a-program-or-script-on-linux-automatically-on-boot-with-systemd

