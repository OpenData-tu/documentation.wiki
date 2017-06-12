# Run Kafka locally on Docker (Mac only)

Step by step manual on how to run Kafka with Docker on your Mac.

## Prerequisite
I'll be using only `Docker Toolbox`. You can run `Docker Toolbox` and `Docker for Mac` at the same time but that probably will cause you some headache. Just remove `Docker for Mac` if you already have it installed before you start. For more information about this issue check out (this)[https://docs.docker.com/docker-for-mac/docker-toolbox/].

We will need as well to install VirtualBox `https://www.virtualbox.org/wiki/Downloads`
## Install Docker Toolbox using Homebrew
Just run this make 
`brew cask install docker-toolbox`

You either can download it as `pkg` (here)[https://docs.docker.com/docker-for-mac/docker-toolbox/]
or just use Homebrew.
```bash
brew install caskroom/cask/docker-toolbox
```

Now when you run `docker-machine ls` the output should be something like:
```bash
NAME      ACTIVE   DRIVER       STATE     URL   SWARM   DOCKER    ERRORS
default   -        virtualbox   Stopped                 Unknown
```

If that wasn't the case just remove your default machine and create a new one.

```bash
docker-machine rm default 
docker-machine create --driver virtualbox default
```

