![enter image description here](https://i.postimg.cc/MTGqtx4h/otgserver-logo-arte.png)

O **Otg Server** aconselha uso do Ubuntu 20.04 LTS, 22.04 LTS **(SEMPRE EM 64 BITS)**

**[1. Instale o software necessário]**
	O comando a seguir instalará Git, CMake, um compilador e as bibliotecas usadas pelo The Forgotten Server.

**Detalhe:** O Git será usado para baixar o código-fonte e o CMake será usado para gerar os arquivos de construção.

**Comandos:**

    sudo apt-get install git cmake build-essential libluajit-5.1-dev libmysqlclient-dev libboost-date-time-dev libboost-system-dev libboost-iostreams-dev libpugixml-dev libcrypto++-dev libfmt-dev boost-filesystem libboost-filesystem-dev

 
**[2. Baixe o código-fonte]**

    cd /home/ && git clone --recursive https://github.com/otg-br/otg-server.git

**[3. Gere os arquivos de construção]**

    cd /home/global-11x/engine && mkdir build && cd build && cmake .. && make -j`nproc`

**[4. Instale o LAMP]**
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04-pt

**[5. Instale o PHPMYADMIN]**
https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-20-04