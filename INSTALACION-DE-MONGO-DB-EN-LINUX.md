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
