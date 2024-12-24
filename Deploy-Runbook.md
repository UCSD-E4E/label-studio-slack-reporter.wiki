# Steps
1. Log in to n.hui.813@fabricant.ucsd.edu
2. `cd` to `~/workspace/fishsense/label-studio-slack-reporter`
3. `git pull` to latest commit
4. `cd` to `~/n_hui_fabricant_services`
5. `docker compose up --force-recreate --build -d`
6. Monitor https://dashboard.waiter.ucsd.edu/d/de6xhtzuore2ob/label-studio-slack-reporter?from=now-6h&to=now&timezone=browser&refresh=auto for updated version and up since times.  Service should come up within 5 minutes.