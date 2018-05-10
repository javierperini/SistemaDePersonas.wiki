# Como instalar el entorno
## Requerimientos
* Python 2.7.6
* Django 1.10
* pip
* virtualenv

### Instalar python
~~~
sudo apt-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
cd ~/Downloads/
wget http://python.org/ftp/python/2.7.6/Python-2.7.6.tgz
tar -xvf Python-2.7.6.tgz
cd Python-2.7.6
./configure
make
sudo checkinstall
~~~
### Instalar Pip
~~~
apt-get -y install python-pip
~~~

### Instalar VirtualEnv
~~~
 [sudo] pip install virtualenv
~~~
 
 ## Configurar el entorno
 
 1- clonar el repo con 
 ~~~
 git clone https://github.com/javierperini/SistemaDePersonas.git
 ~~~
 2- Crear un virtualenv (es una maquina virtual para instalar las dependencias que son necesarias para el proyecto, no contaminas tu maquina con dependencias de mas).
 ~~~
 cd SistemaDePersonas/
 virtualenv sistemaDePersonasWS
 ~~~
 Una vez hecho esto se tuvieron que haber creado carpetas /bin/ /lib/ /local/ /include/. 
 
 3- Paso siguiente ejecutar  
 ~~~
 cd sistemaDePersonasWS/
# Activa virtualenv
source bin/activate
# Instala dependencias
pip install -r requirements.txt

# Aplica migraciones de base de datos
cd sistemaDePersonasWS/sistemaDePersonasWS/

./manage.py loaddata db.json
./manage.py migrate

# Da de alta el servidor
./manage runserver

# Aclaracion para salir de virtualenv
deactivate
 ~~~

  

