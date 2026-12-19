# 0.3.8
- request and store the `screenIdSecret` the sender service now requires on `/bc/bind` and pairing requests (fixes `HTTP 403: Invalid or missing screen id secret.`)
- automatically replace pre-secret or refused screen IDs without a manual reset
- route music app DIAL launches with `topic=music` to the music screen

# 0.3.7
- code cleanup, no change in behaviour

# 0.3.6
- install and update straight from GitHub: Plugin Manager > Add plugin, or the install link in the README

# 0.3.5
- fixes 0.3.4 not installing ("Unexpected or duplicate ZIP entry: NOTICE")

# 0.3.4
- download now includes the license and credits files (did not install, use 0.3.5)

# 0.3.3
- keep player open when sender closes

# 0.3.2
- stays discoverable on kiosks that also run a DLNA renderer
- finds its way back onto the network after Wi-Fi or IP changes
- add broadcast every 30 seconds

# 0.3.0
- first release
