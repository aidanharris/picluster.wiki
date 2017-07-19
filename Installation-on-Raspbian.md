Raspbian is the Raspberry Pi Foundation's offical supported operating system. You can download it from their website [here](https://www.raspberrypi.org/downloads/raspbian/).

# Preperation

Before we begin make sure your system is up to date as follows:

```sh
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get dist-upgrade -y
```

# Install Docker

The following section is taken in part from the official docker installation guide which you can read [here](https://docs.docker.com/engine/installation/linux/docker-ce/debian/#install-using-the-repository).

```sh
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
echo "deb [arch=armhf] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list # Add the docker repo
sudo apt-get update # Refresh the package list
sudo apt-get install -y docker-ce # Install docker
sudo systemctl enable docker # Enable it
sudo systemctl start docker # Start it
```

You can test that docker is working correctly as follows:

```sh
sudo docker run -it --rm armhf/busybox echo 'It Works!'
```

If everything is working correctly you should see the text 'It Works!' printed to your terminal.

# Install Nodejs

The version of nodejs shipped in Raspbian is pretty old. You can update it using [nodesource](https://github.com/nodesource/distributions#deb).

For the latest version:

```sh
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y git nodejs
```

For the latest LTS version:

```sh
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y git nodejs
```

# Clone and install PiCluster

Note: If you didn't install git while installing node, do that now (`sudo apt-get install -y git`)

This assumes you're installing the agent, server and web application on the same machine. For detailed installation instructions consult the [README.md](https://github.com/rusher81572/picluster#picluster) file.

```sh
git clone https://github.com/rusher81572/picluster ~/picluster
for dir in {'agent','server','web'}
do
  cd ~/picluster/"$dir"
  npm install
done
```

Create a symlink pointing to your picluster folder for the root user:

```sh
sudo ln -fs ~/picluster /root/picluster
```

Copy the systemd units:

```sh
sudo cp -f ~/picluster/systemd/*.service /lib/systemd/system/
```

Reload, enable and start the services:

```sh
sudo systemctl daemon-reload
for unit in {'server','agent','web'}
do
  sudo systemctl enable picluster-$unit.service
  sudo systemctl start picluster-$unit.service
done
```

Point your browser to your pi's ip address (Hint: Use `ip addr` if you don't know this) at port 3003 and you should be presented with the web application. The default login details are Username: admin Password: admin although you are encouraged to change these.
