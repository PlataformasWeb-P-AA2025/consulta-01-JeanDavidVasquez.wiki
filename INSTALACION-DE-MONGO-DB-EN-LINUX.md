INSTALACIÓN DE MONGO DB EN LINUX

## Número 1: Actualizar los índices de los paquetes

Antes de instalar MongoDB, debemos asegurarnos de que los índices de los paquetes estén actualizados. Esto garantiza que los paquetes que se instalen estén en su versión más reciente.

```bash
sudo apt update
```
![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/Captura%20desde%202025-05-31%2013-11-31.png)

## Número 2: Importa la clave pública del repositorio de MongoDB

Debemos comprobar si ya disponemos de la instalación de gnupg y curl.
Si no esta debemos instalarlo. 

```bash
sudo apt-get install gnupg curl
```
![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap3.png)

## Número 3: Clave pública GPG de MongoDB

Una vez comprobado, deberemos importar la clave pública GPG de MongoDB, ejecutando el siguiente comando:

```bash
curl -fsSL https://pgp.mongodb.com/server-6.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-6.0.gpg --dearmor
```
![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap4.png)

## Número 4: Añadimos el repositorio de MongoDB

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-6.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
```

![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap4.png)

## Número 5: Actualiza la lista de repositorios

El comando anterior actualizará la lista de repositorios y de paquetes disponibles, incluyendo el nuevo repositorio de MongoDB que hemos añadido en el paso anterior.

```bash
apt-get update
```

![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap5.png)

## Número 6: Instala MongoDB mediante el gestor de paquetes

Instalamos MongoDB

```bash
sudo apt-get install -y mongodb-org
```

![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap6.png)

## Número 7: Iniciar MongoDB.

Podemos iniciar MONGODB emitiendo el siguiente comando:

```bash
sudo systemctl start mongod
```

![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap7.png)

## Número 8: Verifique que MongoDB se haya iniciado correctamente.

Verificamos si esta todo correcto.

```bash
sudo systemctl status mongod
```

![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap8.png)

## Número 9: Comience a utilizar MongoDB.

Comience a utilizar MongoDB.

```bash
mongosh
```
![](https://github.com/PlataformasWeb-P-AA2025/consulta-01-JeanDavidVasquez/blob/main/imagenes/cap9.png)

## Número 10: BIBLIOGRAFIA

https://www-mongodb-com.translate.goog/docs/manual/tutorial/install-mongodb-on-ubuntu/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc&_x_tr_hist=true#std-label-install-mdb-community-ubuntu

https://www.swhosting.com/es/comunidad/manual/como-instalar-mongodb-en-tu-servidor-linux