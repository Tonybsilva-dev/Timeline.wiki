
<p align="center" > 
<img src="https://i.pinimg.com/564x/ab/0f/5a/ab0f5a67333d1aea7746828670649645.jpg" alt="Minha Figura" width="500px" />
</p> 
<h1 align="center"> Install Workbench</h1>


Instalando o MySQL Workbench no Ubuntu e derivados
Para instalar o MySQL Workbench no Ubuntu, faça o seguinte:

Passo 1. Abra um terminal (Usando o Dash ou pressionando as teclas CTRL+ALT+T);

Passo 2. Atualize o APT com o comando:
```sh
sudo apt-get update
```
Passo 3. Confira a versão do seu sistema, para isso, use o seguinte comando no terminal:
```sh
lsb_release -rs
```
Passo 4. Se estiver usando Ubuntu 20.04 ou compatível, use o comando abaixo para baixar o programa.
```sh
wget http://cdn.mysql.com/Downloads/MySQLGUITools/mysql-workbench-community_8.0.21-1ubuntu20.04_amd64.deb -O mysql-workbench-community.deb
```


Passo 5. Instale o pacote baixado com o comando a seguir (mesmo que apareça um erro, vá para o próximo passo que ele corrigirá tudo);
```sh
sudo dpkg -i mysql-workbench-community.deb
```

Passo 6. Para instalar as dependências e finalizar a instalação, use o comando:
```sh
sudo apt-get -f install
```

<p align="center" > 
<img src="https://cdn.freebiesupply.com/logos/large/2x/mysql-logo-png-transparent.png" alt="Minha Figura" width="500px" />
</p> 
<h1 align="center"> Install sql-server</h1>

```sh
sudo apt install sql-server
```

### Alterando a senha padrão do usuário root
```mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourRootPassword';
```

### Criando novo usuário
```mysql
CREATE USER 'newuser'@'localhost' IDENTIFIED BY '123546';
```
### Garantindo privilégios ao novo usuário
```mysql
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
```

### Recarregando privilégios
```mysql
FLUSH PRIVILEGES;
```

### Como atribuir permissões de usuário distintas


Aqui está uma lista curta de outras permissões comuns possíveis das quais os usuários podem usufruir.

1. ALL PRIVILEGES — como vimos anteriormente, isso garante ao usuário do MySQL acesso completo a um banco de dados (ou, se nenhum banco de dados for selecionado, acesso global a todo o sistema)
2. CREATE — permite criar novas tabelas ou bancos de dados
3. DROP — permite deletar tabelas ou bancos de dados
4. DELETE — permite excluir linhas de tabelas
5. INSERT — permite inserir linhas em tabelas
6. SELECT - permite usar o comando SELECT para ler os bancos de dados
7. UPDATE — permite atualizar linhas de tabelas
8. GRANT OPTION — permite conceder ou remover privilégios de outros usuários

```mysql
GRANT type_of_permission ON database_name.table_name TO 'username'@'localhost';
```

### Revogando privilégios (caso necessário)

```mysql
REVOKE type_of_permission ON database_name.table_name FROM 'username'@'localhost';
```

### Revisando permissões de um usuário
```mysql
SHOW GRANTS FOR 'username'@'localhost';
```

### Deletando um usuário
```mysql
DROP USER 'username'@'localhost';
```

---

<p align="center" > 
<img src="https://miro.medium.com/max/6000/1*WNv2vYX_vB2RA_O43Phrmw.gif" alt="Minha Figura" width="500px" />
</p> 
<h1 align="center">Tips</h1>

### CREATE/USE/SHOW DATABASE

```mysql

CREATE DATABASE jellyStudio;
USE jellyStudio;
SHOW TABLES;

```

### CREATE TABLE

```mysql
CREATE TABLE user (id int NOT NULL AUTO_INCREMENT, 
name VARCHAR(255),
user_name VARCHAR(255), 
email VARCHAR(255), 
level VARCHAR(3), 
sex CHAR(1), 
birth DATE,
street VARCHAR(255),
suite VARCHAR(255),
city VARCHAR(255),
zip_code VARCHAR(255),
lat INT,
log INT,
phone VARCHAR(100),
emergency_phone VARCHAR(100), 
status_id int(1), 
created_at DATE, 
updated_at DATE ,
primary key(id));

SELECT * FROM user;
DROP TABLE user;

CREATE TABLE status (id int NOT NULL AUTO_INCREMENT, status VARCHAR(255), created_at TIMESTAMP, updated_at TIMESTAMP ,primary key(id));

SELECT * FROM status;
DROP TABLE status;
```

### INSERT VALUES

```mysql
INSERT INTO status (status, created_at, updated_at)
VALUES ('Active', CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());
```

### ADD FOREING KEY

```mysql
ALTER TABLE `jellyStudio`.`user` 
ADD INDEX `status_id_idx` (`status_id` ASC) VISIBLE;
;
ALTER TABLE `jellyStudio`.`user` 
ADD CONSTRAINT `status_id`
  FOREIGN KEY (`status_id`)
  REFERENCES `jellyStudio`.`status` (`id`)
  ON DELETE SET NULL
  ON UPDATE NO ACTION;
```