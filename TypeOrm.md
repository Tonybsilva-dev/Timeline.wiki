<p align="center" > 
<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--QWPTIPNw--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://raw.githubusercontent.com/typeorm/typeorm/master/resources/logo_big.png" alt="Minha Figura" width="500px" />
</p> 





---

<h1 align="center"> Tips </h1>

### Criar uma migration

```sh
yarn typeorm migration:create -n CreateAppointments
```

### Executar uma migration (Method Up)

```sh
yarn typeorm migration:run 
```

### Reverter uma migration (Method Down)

```sh
yarn typeorm migration:revert
```

### IMPORTANT

Você só pode alterar/reverter uma migration SE ELA NÃO FOI ENVIADA AINDA PARA UM CONTROLE DE VERSÃO caso contrário, cria-se uma nova migration 
para aplicar as alterações na migration existente


### Migrations executadas

```sh
yarn typeorm migration:show
```

