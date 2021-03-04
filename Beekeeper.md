<p align="center" > 
<img src="https://dashboard.snapcraft.io/site_media/appmedia/2020/03/512x512_4JGJ8f7.png" alt="Minha Figura" width="300px" />
</p> 
<h1 align="center"> Install Beekeeper</h1>


> Good for Sqlite3


### Install our GPG key
```
wget --quiet -O - https://deb.beekeeperstudio.io/beekeeper.key | sudo apt-key add -
```

### add our repo to your apt lists directory
```
echo "deb https://deb.beekeeperstudio.io stable main" | sudo tee /etc/apt/sources.list.d/beekeeper-studio-app.list
```

### Update apt and install
```
sudo apt update
sudo apt install beekeeper-studio
```
### Via Snapd
```
sudo snap install beekeeper-studio
```