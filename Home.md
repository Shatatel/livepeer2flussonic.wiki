Welcome to the livepeer2flussonic wiki!

Here is a simple idea:
You have Livepeer transcoded [streams](https://livepeer.live/api/broadcaster) and want to deliver them further with some media server.

So [Flussonic](https://flussonic.com/flussonic-media-server) could your be choice then.

# Usage
### 1. get flussonic test license [here](https://flussonic.com/prices) (push "try it" and fill in the pop-up form) 

### 2. get let's say Ubuntu 16.04 machine

### 3. install flussonic there with the following `curl -sSf https://flussonic.com/public/install.sh | sh` and run it

### 4. pull the "core" and make it executable over `chmod +x core`

### 5. fill in the login+pass, and launch `watch -n 360 ./core.sh`

The streams from the Livepeer will be appearing the ondemand more every 360 seconds.