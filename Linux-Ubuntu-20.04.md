<h1 align="center" >  My Setup Ubuntu</h1>

<p align="center" > 
<img src="https://assets.ubuntu.com/v1/8dd99b80-ubuntu-logo14.png" alt="Minha Figura" width="500px" />
</p> 

---
<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--mF20uxm0--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/ikysur95osy0deokuuji.png" alt="Minha Figura" width="500px" />
</p> 

### Visual Studio Code (Recommendation)

```sh
sudo snap install code --classic
```
---

<p align="center" > 
<img src="https://www.ivaylopavlov.com/wp-content/uploads/2017/04/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6f686d797a73682f6f682d6d792d7a73682d6c6f676f2e706e67-1280x720.png" alt="Minha Figura" width="500px" />
</p> 

### Oh My Zsh (Z Shell)

```sh
sudo apt install curl wget git
sudo apt install zsh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
#### Para modificar o tema 
```sh
nano ~/.zshrc
```

#### Minhas preferências (Terminal)
Tema : ``` agnoster ```

Background Color: ``` #221A2B ```

Comando Personalizado: ``` zsh ```

Fonte: ``` Jetbrains Mono Medium 12px ```

#### Example

<p align="center" > 
<img src="https://i.imgur.com/MQRkvFa.png.png" alt="Minha Figura" />
</p> 


---
<p align="center" > 
<img src="https://developer.spotify.com/assets/branding-guidelines/logo@2x.png" alt="Minha Figura" width="500px" />
</p> 

### Spotify (Indispensable)

```sh
sudo apt install curl

curl -sS https://download.spotify.com/debian/pubkey_0D811D58.gpg | sudo apt-key add - 
echo "deb http://repository.spotify.com stable non-free" | sudo tee /etc/apt/sources.list.d/spotify.list

sudo apt-get update && sudo apt-get install spotify-client
```
---

<p align="center" > 
<img src="https://www.abeautifulsite.net/uploads/2016/04/nodejs.png?width=600&key=e29b3acd7da48dbe62199ba284591dc6e8abd8cb9ce286f5cf89b53a494a9b39" alt="Minha Figura" width="500px" />
</p>
 
### Node

```sh
sudo apt install nodejs
```
---
<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--2FOnSSHP--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://thepracticaldev.s3.amazonaws.com/i/7pryn9ls88giuc9m8cau.png" alt="Minha Figura" width="500px" />
</p> 

### Npm

```sh
sudo apt install npm
```
---
<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--zWTMuY7a--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/0avfxzyujuuusibanniu.png" alt="Minha Figura" width="500px" />
</p> 

### Git

```sh
sudo apt install git
```
---
<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--0rs15s3N--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/xqrll28hwxwjdhht23w1.jpg" alt="Minha Figura" width="500px" />
</p> 

### Yarn (as sudo)

```sh
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt update && sudo apt install --no-install-recommends yarn
```

---

<p align="center" > 
<img src="https://miro.medium.com/max/920/1*XQsv32ZCqyXL4l9QheyCzg.png" alt="Minha Figura" width="500px" />
</p> 

### Insomnia

```sh
# Add to sources
echo "deb https://dl.bintray.com/getinsomnia/Insomnia /" \
    | sudo tee -a /etc/apt/sources.list.d/insomnia.list

# Add public key used to verify code signature
wget --quiet -O - https://insomnia.rest/keys/debian-public.key.asc \
    | sudo apt-key add -

# Refresh repository sources and install Insomnia
sudo apt-get update
sudo apt-get install insomnia
```
---
<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--1ww1d7pl--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/yncdueg85ednb9mkjtsj.png" alt="Minha Figura" width="500px" />
</p> 

### Docker
```bash
sudo apt update
sudo apt remove docker docker-engine docker.io
sudo apt install docker.io
```

Agora com o Docker instalado, vamos habilitar para que seu serviço seja iniciado automaticamente com o sistema:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```
---

<p align="center" > 
<img src="https://repository-images.githubusercontent.com/44662669/f3f5c080-808b-11ea-9713-2bea65875d95" alt="Minha Figura" width="500px" />
</p> 

### Dbeaver (Free multi-platform database)

```sh
# Comming Soon
```
---

<p align="center" > 
<img src="https://blog.robomongo.org/content/images/2017/02/bottom.png" alt="Minha Figura" width="500px" />
</p> 

### Robo3t (Database viewer MongoDB)

```sh
sudo apt update
sudo snap install robo3t-snap
```
---

<p align="center" > 
<img src="https://i.blogs.es/a1f82d/telegram/450_1000.jpg" alt="Minha Figura" width="500px" />
</p> 

### Telegram (Best Messenger)

```sh
sudo add-apt-repository ppa:atareao/telegram
sudo apt update && sudo apt install telegram
```


<p align="center" > 
<img src="https://linuxnewbiesince1996.files.wordpress.com/2020/02/1.png?w=616" alt="Minha Figura" width="300px" />
</p> 

### Timeshift (Backups)

```sh
sudo add-apt-repository -y ppa:teejee2008/timeshift
sudo apt-get update
sudo apt-get install timeshift
```