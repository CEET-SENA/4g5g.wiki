<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="http://www.openairinterface.org/">
         <img src="https://github.com/CEET-SENA/spectrumanalyzer/assets/172843591/c4225b60-514d-483d-aec1-66559bcf4329" alt="" border=3 height=50 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "5">Instalacion de redes 4G 5G</font></b>
    </td>
  </tr>
</table>

# Author
**Luis Felipe Ariza Vesga** (larizav@sena.edu.co)
# Descripción
El siguiente tutorial explica los pasos necesarios para realizar la instalacion del software para el despliegue de una red celular 4G o 5G con los servicios de datos, SMS y IMS, utilizando software de proposito general o mediante el uso de estaciones base como Baicells. Es muy importante que el investigador dedique una maquina con al menos 30 GB de disco duro. Mejores desempenos se logran utilizando discos M.2.

# 1. Instalacion de docker:
```shell
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" -y
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

```
# 2. Instalacion de docker compose

```shell
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose –version
docker-compose version 1.26.0, build d4451659
```

# 3. Instalacion de Wireshark

```shell
apt update
apt upgrade
apt install net-tools mlocate traceroute git python3 python3-pip wireshark xterm -y
sudo usermod -aG wireshark $(whoami)

```
# 4. Generacion imagen con los componentes de open5GS  

```shell
cd /home/lfarizav/docker_open5gs/base
lfarizav@4g5g:~/docker_open5gs/base$ docker build --no-cache --force-rm -t docker_open5gs .
[+] Building 175.2s (23/23) FINISHED                                                                                                                                     docker:default
 => [internal] load build definition from Dockerfile                                                                                                                               0.0s
 => => transferring dockerfile: 4.47kB                                                                                                                                             0.0s
 => WARN: FromAsCasing: 'as' and 'FROM' keywords' casing do not match (line 27)                                                                                                    0.0s
 => [internal] load metadata for docker.io/library/ubuntu:focal                                                                                                                    1.5s
 => [internal] load .dockerignore                                                                                                                                                  0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [internal] load build context                                                                                                                                                  0.0s
 => => transferring context: 4.59kB                                                                                                                                                0.0s
 => [builder 1/6] FROM docker.io/library/ubuntu:focal@sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc                                                      3.6s
 => => resolve docker.io/library/ubuntu:focal@sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc                                                              0.0s
 => => sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc 1.13kB / 1.13kB                                                                                     0.0s
 => => sha256:d86db849e59626d94f768c679aba441163c996caf7a3426f44924d0239ffe03f 424B / 424B                                                                                         0.0s
 => => sha256:5f5250218d28ad6612bf653eced407165dd6475a4daf9210b299fed991e172e9 2.30kB / 2.30kB                                                                                     0.0s
 => => sha256:9ea8908f47652b59b8055316d9c0e16b365e2b5cee15d3efcb79e2957e3e7cad 27.51MB / 27.51MB                                                                                   2.9s
 => => extracting sha256:9ea8908f47652b59b8055316d9c0e16b365e2b5cee15d3efcb79e2957e3e7cad                                                                                          0.5s
 => [stage-1  2/13] RUN apt-get update &&     apt-get install -y --no-install-recommends         curl         ca-certificates         libssl-dev         libyaml-dev         lib  35.5s
 => [builder 2/6] RUN apt-get update &&     apt-get install -y --no-install-recommends         python3-pip         python3-setuptools         python3-wheel         ninja-build   48.6s
 => [stage-1  3/13] RUN pip3 install click                                                                                                                                         1.2s
 => [stage-1  4/13] RUN mkdir -p /etc/apt/keyrings                                                                                                                                 0.1s
 => [stage-1  5/13] RUN curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg &&     NODE_MAJOR=20 &&     ech  11.7s
 => [builder 3/6] RUN mkdir -p /etc/apt/keyrings                                                                                                                                   0.2s
 => [stage-1  6/13] RUN update-ca-certificates                                                                                                                                     0.7s
 => [builder 4/6] RUN curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg &&     NODE_MAJOR=20 &&     echo "  9.9s 
 => [builder 5/6] RUN git clone --recursive https://github.com/open5gs/open5gs && cd open5gs &&     git checkout 322719f3e729aafacf531e85552d7a977fff3e2a && meson build --prefi  84.9s 
 => [builder 6/6] RUN cd open5gs/webui && npm ci                                                                                                                                  21.5s 
 => [stage-1  7/13] COPY --from=builder /open5gs/install/bin /open5gs/install/bin                                                                                                  0.1s 
 => [stage-1  8/13] COPY --from=builder /open5gs/install/etc /open5gs/install/etc                                                                                                  0.0s 
 => [stage-1  9/13] COPY --from=builder /open5gs/install/include /open5gs/install/include                                                                                          0.0s 
 => [stage-1 10/13] COPY --from=builder /open5gs/install/lib /open5gs/install/lib                                                                                                  0.3s 
 => [stage-1 11/13] COPY --from=builder /open5gs/webui /open5gs/webui                                                                                                              2.4s 
 => [stage-1 12/13] WORKDIR open5gs                                                                                                                                                0.0s 
 => [stage-1 13/13] COPY open5gs_init.sh /                                                                                                                                         0.0s 
 => exporting to image                                                                                                                                                             1.3s
 => => exporting layers                                                                                                                                                            1.3s
 => => writing image sha256:49a19d25a84fbb0942150cb996ca1630f7aac2fb2ad82b9c4c27eadaa949a196                                                                                       0.0s
 => => naming to docker.io/library/docker_open5gs                                                                                                                                  0.0s
```

# 5.  Generacion imagen docker de Kamailio IMS

```shell
lfarizav@4g5g:~/docker_open5gs/base$ cd ../ims_base
docker build --no-cache --force-rm -t docker_kamailio .
[+] Building 164.1s (12/12) FINISHED                                                                                                                                     docker:default
 => [internal] load build definition from Dockerfile                                                                                                                               0.0s
 => => transferring dockerfile: 2.42kB                                                                                                                                             0.0s
 => [internal] load metadata for docker.io/library/ubuntu:focal                                                                                                                    0.4s
 => [internal] load .dockerignore                                                                                                                                                  0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => CACHED [1/7] FROM docker.io/library/ubuntu:focal@sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc                                                       0.0s
 => [internal] load build context                                                                                                                                                  0.0s
 => => transferring context: 4.72kB                                                                                                                                                0.0s
 => [2/7] RUN apt-get update &&  apt-get -y install mysql-server tcpdump screen tmux ntp ntpdate git-core dkms      gcc flex bison libmysqlclient-dev make libssl-dev libcurl4-o  67.7s
 => [3/7] RUN mkdir -p /usr/local/src/ && cd /usr/local/src/ &&  git clone https://github.com/kamailio/kamailio &&  cd kamailio && git checkout 0da3eb3f94c087b272ebbe19c42fd933  16.2s 
 => [4/7] RUN cd /usr/local/src/kamailio && make cfg                                                                                                                               0.2s 
 => [5/7] COPY modules.lst /usr/local/src/kamailio/src                                                                                                                             0.0s 
 => [6/7] RUN cd /usr/local/src/kamailio &&  make -j`nproc` Q=0 all | tee make_all.txt &&  make install | tee make_install.txt &&  ldconfig                                       74.5s 
 => [7/7] COPY kamailio_init.sh /                                                                                                                                                  0.0s 
 => exporting to image                                                                                                                                                             5.1s 
 => => exporting layers                                                                                                                                                            5.0s 
 => => writing image sha256:2a883319f8a89c4e29e9b6c8e84e4ca1c2d50129cc6eb9d5dbb5da7e1b029c09                                                                                       0.0s 
 => => naming to docker.io/library/docker_kamailio                                                                                                                                 0.0s 
```

# 6. Generacion imagen docker de los componentes del emulador srsRAN y el driver UHD de la USRP

```shell
lfarizav@4g5g:~/docker_open5gs/ims_base$ cd ../srslte
docker build --no-cache --force-rm -t docker_srslte .
[+] Building 459.6s (9/9) FINISHED                                                                                                                                       docker:default
 => [internal] load build definition from Dockerfile                                                                                                                               0.0s
 => => transferring dockerfile: 2.67kB                                                                                                                                             0.0s
 => [internal] load metadata for docker.io/library/ubuntu:focal                                                                                                                    0.7s
 => [internal] load .dockerignore                                                                                                                                                  0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => CACHED [1/5] FROM docker.io/library/ubuntu:focal@sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc                                                       0.0s
 => [2/5] RUN apt-get update &&     apt-get -y install cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev git     libzmq3-dev libboost-  145.4s
 => [3/5] RUN add-apt-repository ppa:ettusresearch/uhd &&     apt update && apt -y install libuhd-dev uhd-host &&     uhd_images_downloader                                       88.2s 
 => [4/5] RUN git clone https://github.com/srsran/srsRAN_4G.git &&     cd srsRAN_4G &&     git checkout 4eb990c9c6ad9b0af943bba71d0f8355b3ebb259 &&     mkdir build && cd build  219.1s 
 => [5/5] RUN cd srsRAN_4G/build && srsran_install_configs.sh service                                                                                                              0.2s 
 => exporting to image                                                                                                                                                             5.9s 
 => => exporting layers                                                                                                                                                            5.9s 
 => => writing image sha256:dfc3dc0bf76f30a913609bf048c3810e7533cdbfabd6b5d97d81a522e01d84fc                                                                                       0.0s 
 => => naming to docker.io/library/docker_srslte                                                                                                                                   0.0s 

```
# 7. Correr las variables de entorno almacenadas en .env y habilitar caracteristicas para emulacion de red celular
Recuerde primero abrir el archivo .env y cambiar la DOCKER_HOST_IP=xxx.xxx.xxx.xxx.
En mi maquina reviso cual IP esta asignada al HOST de DOCKER:
```shell
wlp3s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.10.4  netmask 255.255.255.0  broadcast 192.168.10.255
        inet6 fe80::8bd7:89a1:e72d:4f9a  prefixlen 64  scopeid 0x20<link>
        ether 6c:40:08:bc:ed:02  txqueuelen 1000  (Ethernet)
        RX packets 23444  bytes 22786656 (22.7 MB)
        RX errors 0  dropped 0  overruns 0  frame 237
        TX packets 11428  bytes 3557088 (3.5 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 18 
```
En este caso DOCKER_HOST_IP=192.168.10.4. Ahora si es tiempo de correr los siguientes comandos necesarios para correr el software de los contenedores desplegados
```shell
lfarizav@4g5g:~/docker_open5gs/srslte$ cd ..                                                                                                                                            
set -a
source .env
sudo ufw disable
sudo sysctl -w net.ipv4.ip_forward=1
sudo cpupower frequency-set -g performance
Firewall stopped and disabled on system startup
net.ipv4.ip_forward = 1
Setting cpu: 0
Setting cpu: 1
Setting cpu: 2
Setting cpu: 3
Setting cpu: 4
Setting cpu: 5
Setting cpu: 6
Setting cpu: 7
Setting cpu: 8
Setting cpu: 9
Setting cpu: 10
Setting cpu: 11
```

# 8. Desplegar red celular
Durante este proceso, se descargan imagenes desde internet para completar todas las aplicaciones necesarias en la emulacion de redes celulares 4G y 5G

```shell
lfarizav@4g5g:~/docker_open5gs$ docker compose -f 4g-volte-deploy.yaml up -d
WARN[0000] /home/lfarizav/docker_open5gs/4g-volte-deploy.yaml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion 
[+] Running 28/28
 ✔ portainer Pulled                                                                                                                                                               11.1s 
   ✔ 57654d40e0a5 Pull complete                                                                                                                                                    0.7s 
   ✔ 1f476acfabd6 Pull complete                                                                                                                                                    0.7s 
   ✔ c85750167d06 Pull complete                                                                                                                                                    2.6s 
   ✔ ba7a906d199d Pull complete                                                                                                                                                    5.5s 
   ✔ 41c0795d4a04 Pull complete                                                                                                                                                    6.0s 
   ✔ 2c750c4fe552 Pull complete                                                                                                                                                    6.8s 
   ✔ d3c7a22f06d6 Pull complete                                                                                                                                                    6.8s 
   ✔ 7dc7ca1784ce Pull complete                                                                                                                                                    9.0s 
   ✔ 7b1a8eb9a5c0 Pull complete                                                                                                                                                    9.5s 
   ✔ 25db273f41ea Pull complete                                                                                                                                                    9.5s 
   ✔ 4f4fb700ef54 Pull complete                                                                                                                                                    9.5s 
 ! osmohlr Warning          pull access denied for docker_osmohlr, repository does not exist or may require 'docker login': denied: requested access to the re...                  1.2s 
 ! metrics Warning          pull access denied for docker_metrics, repository does not exist or may require 'docker login': denied: requested access to the re...                  1.2s 
 ! pyhss Warning            pull access denied for docker_pyhss, repository does not exist or may require 'docker login': denied: requested access to the resour...                1.2s 
 ! mysql Warning            pull access denied for docker_mysql, repository does not exist or may require 'docker login': denied: requested access to the resour...                1.2s 
 ✔ mongo Pulled                                                                                                                                                                   36.9s 
   ✔ 3713021b0277 Pull complete                                                                                                                                                   13.2s 
   ✔ d530feffd030 Pull complete                                                                                                                                                   13.2s 
   ✔ 33eb4d8e3c2b Pull complete                                                                                                                                                   13.3s 
   ✔ 5f6b6ddebd98 Pull complete                                                                                                                                                   13.3s 
   ✔ bdf2f11848eb Pull complete                                                                                                                                                   13.3s 
   ✔ 6c38c0548d3d Pull complete                                                                                                                                                   13.3s 
   ✔ ad44eb05f95c Pull complete                                                                                                                                                   35.3s 
   ✔ 8a906a03f233 Pull complete                                                                                                                                                   35.3s 
 ! rtpengine Warning        pull access denied for docker_rtpengine, repository does not exist or may require 'docker login': denied: requested access to th...                    1.2s 
 ! dns Warning              pull access denied for docker_dns, repository does not exist or may require 'docker login': denied: requested access to the resource i...              1.2s 
 ! osmomsc Warning          pull access denied for docker_osmomsc, repository does not exist or may require 'docker login': denied: requested access to the re...                  1.2s 
[+] Building 218.6s (49/49) FINISHED                                                                                                                                     docker:default
 => [metrics internal] load build definition from Dockerfile                                                                                                                       0.0s
 => => transferring dockerfile: 1.84kB                                                                                                                                             0.0s
 => [mysql internal] load build definition from Dockerfile                                                                                                                         0.0s
 => => transferring dockerfile: 1.68kB                                                                                                                                             0.0s
 => [dns internal] load build definition from Dockerfile                                                                                                                           0.0s
 => => transferring dockerfile: 1.70kB                                                                                                                                             0.0s
 => [osmohlr internal] load build definition from Dockerfile                                                                                                                       0.0s
 => => transferring dockerfile: 2.09kB                                                                                                                                             0.0s
 => [rtpengine internal] load build definition from Dockerfile                                                                                                                     0.0s
 => => transferring dockerfile: 2.65kB                                                                                                                                             0.0s
 => [pyhss internal] load metadata for docker.io/library/ubuntu:focal                                                                                                              1.0s
 => [osmomsc internal] load metadata for docker.io/library/debian:bullseye                                                                                                         1.8s
 => [mysql internal] load .dockerignore                                                                                                                                            0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [dns internal] load .dockerignore                                                                                                                                              0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [rtpengine internal] load .dockerignore                                                                                                                                        0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [metrics internal] load .dockerignore                                                                                                                                          0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => CACHED [pyhss 1/3] FROM docker.io/library/ubuntu:focal@sha256:0b897358ff6624825fb50d20ffb605ab0eaea77ced0adb8c6a4b756513dec6fc                                                 0.0s
 => [rtpengine 2/3] RUN apt-get update &&  apt-get -y install git vim tmux dpkg-dev debhelper libxtables-dev default-libmysqlclient-dev gperf libavcodec-dev libavfilter-dev li  112.1s
 => [mysql internal] load build context                                                                                                                                            0.0s
 => => transferring context: 2.44kB                                                                                                                                                0.0s
 => [mysql 2/5] RUN apt-get update &&     apt-get -y install mysql-server ca-certificates                                                                                         48.6s
 => [dns 2/2] RUN apt-get update &&  apt-get -y install tcpdump screen tmux ntp ntpdate iproute2 net-tools      iputils-ping bind9                                                36.6s
 => [metrics 2/2] RUN apt-get update &&     apt-get install -y wget &&     wget -q https://github.com/prometheus/prometheus/releases/download/v2.40.2/prometheus-2.40.2.linux-$(  39.4s
 => [osmohlr internal] load .dockerignore                                                                                                                                          0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [osmomsc 1/3] FROM docker.io/library/debian:bullseye@sha256:7aef2e7d061743fdb57973dac3ddbceb0b0912746ca7e0ee7535016c38286561                                                  17.9s
 => => resolve docker.io/library/debian:bullseye@sha256:7aef2e7d061743fdb57973dac3ddbceb0b0912746ca7e0ee7535016c38286561                                                           0.0s
 => => sha256:7aef2e7d061743fdb57973dac3ddbceb0b0912746ca7e0ee7535016c38286561 1.85kB / 1.85kB                                                                                     0.0s
 => => sha256:907e428c7d1dd4e3a2458d22da8193e69878d3a23761d12ef9cd1a1238214798 529B / 529B                                                                                         0.0s
 => => sha256:91a3af22c9b3512c42a130ebbe374c10082d45a3ce562164be41dcce0642cac8 1.46kB / 1.46kB                                                                                     0.0s
 => => sha256:73226dab8db5240a2ddbdbe2fb1f0949a911563a62a3d5de3c8669ae708e88de 55.08MB / 55.08MB                                                                                  16.5s
 => => extracting sha256:73226dab8db5240a2ddbdbe2fb1f0949a911563a62a3d5de3c8669ae708e88de                                                                                          1.3s 
 => CACHED [osmomsc 2/3] RUN apt-get update &&     apt-get -y install wget gnupg telnet                                                                                           14.5s 
 => [osmohlr 3/3] RUN wget https://downloads.osmocom.org/packages/osmocom:/latest/Debian_11/Release.key &&     mv Release.key /etc/apt/trusted.gpg.d/osmocom-latest.asc &&     e  10.9s 
 => [dns] exporting to image                                                                                                                                                       0.8s 
 => => exporting layers                                                                                                                                                            0.8s 
 => => writing image sha256:ad17c8d739dfc5bb42f25ec81364a13718f65dc5fe23d6961e817811fb5b1d83                                                                                       0.0s 
 => => naming to docker.io/library/docker_dns                                                                                                                                      0.0s
 => [dns] resolving provenance for metadata file                                                                                                                                   0.0s
 => [metrics] exporting to image                                                                                                                                                   1.1s
 => => exporting layers                                                                                                                                                            1.1s
 => => writing image sha256:b452aafa5eaefa742cfff45e9a1825e57fba9b851396eaf86e9ac515b3c9bb18                                                                                       0.0s
 => => naming to docker.io/library/docker_metrics                                                                                                                                  0.0s
 => [metrics] resolving provenance for metadata file                                                                                                                               0.0s
 => [osmohlr] exporting to image                                                                                                                                                   0.2s
 => => exporting layers                                                                                                                                                            0.2s
 => => writing image sha256:99faf50bc0d741b8050039d38741aef3db4964c4681896d3e7fd31ae31ed2b44                                                                                       0.0s
 => => naming to docker.io/library/docker_osmohlr                                                                                                                                  0.0s
 => [osmohlr] resolving provenance for metadata file                                                                                                                               0.0s
 => [osmomsc internal] load build definition from Dockerfile                                                                                                                       0.0s
 => => transferring dockerfile: 2.13kB                                                                                                                                             0.0s
 => [osmomsc internal] load .dockerignore                                                                                                                                          0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [osmomsc 3/3] RUN wget https://downloads.osmocom.org/packages/osmocom:/latest/Debian_11/Release.key &&     mv Release.key /etc/apt/trusted.gpg.d/osmocom-latest.asc &&     e  13.7s
 => [mysql 3/5] ADD mysql_init.sh /mysql_init.sh                                                                                                                                   0.0s
 => [mysql 4/5] RUN chmod 755 /mysql_init.sh                                                                                                                                       0.1s
 => [mysql 5/5] RUN /etc/init.d/mysql stop                                                                                                                                         0.2s
 => [mysql] exporting to image                                                                                                                                                     2.4s
 => => exporting layers                                                                                                                                                            2.4s
 => => writing image sha256:7195059d0a189bc936ecf013b38355fb5eb3f4e24cb8d27b88df5cf1da57529a                                                                                       0.0s
 => => naming to docker.io/library/docker_mysql                                                                                                                                    0.0s
 => [mysql] resolving provenance for metadata file                                                                                                                                 0.0s
 => [pyhss internal] load build definition from Dockerfile                                                                                                                         0.0s
 => => transferring dockerfile: 2.10kB                                                                                                                                             0.0s
 => [pyhss internal] load .dockerignore                                                                                                                                            0.0s
 => => transferring context: 2B                                                                                                                                                    0.0s
 => [pyhss 2/6] RUN apt-get update &&     apt-get install -y --no-install-recommends         python3-pip         python3-dev         python3-setuptools         python3-wheel     53.2s
 => [osmomsc] exporting to image                                                                                                                                                   0.1s
 => => exporting layers                                                                                                                                                            0.1s
 => => writing image sha256:3a405065609cbf79e5c64c6e76c51b6f92afe9db0966598cc43e107533afaeb1                                                                                       0.0s
 => => naming to docker.io/library/docker_osmomsc                                                                                                                                  0.0s
 => [osmomsc] resolving provenance for metadata file                                                                                                                               0.0s
 => [pyhss 3/6] RUN git clone https://github.com/nickvsnetworking/pyhss &&     cd pyhss && git checkout fa059d56330f6e565a9b546d5a9ed4071c2c9ab6                                   2.0s
 => [pyhss 4/6] RUN cd pyhss && pip3 install -r requirements.txt                                                                                                                  20.9s
 => [rtpengine 3/3] RUN git clone https://github.com/sipwise/rtpengine &&  cd rtpengine && git checkout mr9.4.1 && dpkg-checkbuilddeps &&  dpkg-buildpackage -b -uc -us && cd .  101.3s
 => [pyhss 5/6] RUN mkdir -p /pyhss/log/                                                                                                                                           0.1s
 => [pyhss 6/6] WORKDIR pyhss                                                                                                                                                      0.0s
 => [pyhss] exporting to image                                                                                                                                                     3.3s
 => => exporting layers                                                                                                                                                            3.3s
 => => writing image sha256:465c0177d8220d73a09f59e5e5d6e290bb12f94fd0a488e0341f1903667f570f                                                                                       0.0s
 => => naming to docker.io/library/docker_pyhss                                                                                                                                    0.0s
 => [pyhss] resolving provenance for metadata file                                                                                                                                 0.0s
 => [rtpengine] exporting to image                                                                                                                                                 4.5s
 => => exporting layers                                                                                                                                                            4.5s
 => => writing image sha256:ddd6ea5b10ebaa79b339dcd84835e24a141382efea23ee10b4785aca9d3b3180                                                                                       0.0s
 => => naming to docker.io/library/docker_rtpengine                                                                                                                                0.0s
 => [rtpengine] resolving provenance for metadata file                                                                                                                             0.0s
[+] Running 22/22
 ✔ Network docker_open5gs_default  Created                                                                                                                                         0.1s 
 ✔ Container mysql                 Started                                                                                                                                         0.5s 
 ✔ Container dns                   Started                                                                                                                                         0.4s 
 ✔ Container mongo                 Started                                                                                                                                         0.6s 
 ✔ Container portainer             Started                                                                                                                                         0.7s 
 ✔ Container metrics               Started                                                                                                                                         0.7s 
 ✔ Container rtpengine             Started                                                                                                                                         0.6s 
 ✔ Container smf                   Started                                                                                                                                         0.5s 
 ✔ Container osmohlr               Started                                                                                                                                         0.5s 
 ✔ Container smsc                  Started                                                                                                                                         0.7s 
 ✔ Container pyhss                 Started                                                                                                                                         0.8s 
 ✔ Container osmomsc               Started                                                                                                                                         1.0s 
 ✔ Container hss                   Started                                                                                                                                         1.0s 
 ✔ Container pcrf                  Started                                                                                                                                         0.9s 
 ✔ Container webui                 Started                                                                                                                                         1.0s 
 ✔ Container upf                   Started                                                                                                                                         0.9s 
 ✔ Container sgwc                  Started                                                                                                                                         1.2s 
 ✔ Container sgwu                  Started                                                                                                                                         1.2s 
 ✔ Container icscf                 Started                                                                                                                                         1.1s 
 ✔ Container scscf                 Started                                                                                                                                         1.2s 
 ✔ Container mme                   Started                                                                                                                                         1.4s 
 ✔ Container pcscf                 Started  
```

# 9 Desplegar los contenedores de srsRAN
```shell
lfarizav@4g5g:~/docker_open5gs$ docker compose -f srsenb.yaml up -d
WARN[0000] /home/lfarizav/docker_open5gs/srsenb.yaml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion 
WARN[0000] networks.default: external.name is deprecated. Please set name and external: true 
WARN[0000] Found orphan containers ([pcscf mme scscf icscf sgwu sgwc upf pcrf smsc webui hss pyhss osmomsc mongo portainer mysql osmohlr smf metrics rtpengine dns]) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up. 
[+] Running 1/1
 ✔ Container srsenb  Started   
```
# 10. Ingresar a portainer desde el navegador web
Para ello ingresaremos en el navegador lo siguiente: 192.168.10.4:9443. 
```shell
Usuario=admin
Contrasena=portainer.io
```
![image](https://github.com/user-attachments/assets/33ca46d6-63ae-4619-b6b6-3a75b75f17fe)

Luego damos click en live connect,
![Screenshot from 2024-08-02 09-04-15](https://github.com/user-attachments/assets/23aee66f-f945-4334-b3a9-d83db4b4a2bb)

Revisamos en el dashboard la configuracion del despliegue, ofreciendo informacion general del numero de imagenes, contenedores y volumenes.

![Screenshot from 2024-08-02 09-04-33](https://github.com/user-attachments/assets/9abcbf67-683d-44a7-89a2-35f656686187)

Revisamos las imagenes del despliegue

![Screenshot from 2024-08-02 09-04-49](https://github.com/user-attachments/assets/83cdd144-7baf-4912-887d-127d0728a845)

Revisamos los contenedores del despliegue

![Screenshot from 2024-08-02 09-05-07](https://github.com/user-attachments/assets/f3318015-05ac-4015-a9e0-f310d3031fac)

Ingresamos a la consola del contenedor srsenb
 
![Screenshot from 2024-08-02 09-11-34](https://github.com/user-attachments/assets/76d20518-3bc4-4845-a9cb-18f9b4c02cdf)

Damos click en connect para interactuar con srsRAN. Si queremos correr la estacion base usando la USRP, podemos ejecutar:
```shell
srsenb
```

![Screenshot from 2024-08-02 09-11-50](https://github.com/user-attachments/assets/e5115717-eb6e-4d4a-93b7-ea18618cbea1)

# 11. Configuracion de los abonados para servicios de datos, IMS y SMS
En este punto ingresamos en navegador y escribimos lo siguiete: 192.168.10.4:9999
```shell
Usuario=admin
Contrasena=1423
```
![Screenshot from 2024-08-02 09-13-56](https://github.com/user-attachments/assets/b73374c7-5588-4629-b386-0303d307eda3)

No tenemos ningun abonado configurado. Vamos a crear dos abonados que corresponden a la siguiente tabla:

```shell

SIM 1

IMSI       | 001010000010001
MSISDN     | 10001
MCC        | 001
MNC        | 01
ADM1       | 87025588
ICCID      | 8988211000000543515
Ki         | 5BAD8598D1F631E3ED76F9333B8AA26F
OPc        | BA5205DDC6FCA1DF6B83A1CC69859514
ICCID      | 8988211000000543515
IMS DOMAIN | ims.mnc001.mcc001.3gppnetwork.org
IMPI       | 001010000010001@ims.mnc001.mcc001.3gppnetwork.org
IMPU       | sip:001010000010001@ims.mnc001.mcc001.3gppnetwork.org tel:10001 sip:10001@ims.mnc001.mcc001.3gppnetwork.org
PCSCF      | pcscf.ims.mnc001.mcc001.3gppnetwork.org 
KIC1       | CD9DB47453E5691B48971F86DFB408CE
KID1       | 35132A622B39BFCCA25B84FE61C088BF
KIK1       | 3381C956F30710A607061D5414F5F040
```
```shell

SIM 2

IMSI       | 001010000010002
MSISDN     | 10002
MCC        | 001
MNC        | 01
ADM1       | 45314232
ICCID      | 8988211000000543523
Ki         | DA4EDB6503743D404DA2F91A4446C26F
OPc        | 1CFA68FDE88DCA322C1BF33D0F2709A0
ICCID      | 8988211000000543523
IMS DOMAIN | ims.mnc001.mcc001.3gppnetwork.org
IMPI       | 001010000010002@ims.mnc001.mcc001.3gppnetwork.org
IMPU       | sip:001010000010002@ims.mnc001.mcc001.3gppnetwork.org tel:10002 sip:10002@ims.mnc001.mcc001.3gppnetwork.org
PCSCF      | pcscf.ims.mnc001.mcc001.3gppnetwork.org 
KIC1       | 056C8B738C1BCECA4F3A9C722E65562B
KID1       | 3F1D9A5FCEBB175644FDFDCBDE6B0E7C
KIK1       | 4054195F4984B8DA0ABF5B62393F0435
```
Oprimimos el botol + para empezar a configurar nuestro primer abonado

![Screenshot from 2024-08-02 09-14-14](https://github.com/user-attachments/assets/815fa66a-4b3f-43d2-9ab3-42dcafbbdaef)

El menu que se despliega es el siguiente

![Screenshot from 2024-08-02 09-14-26](https://github.com/user-attachments/assets/0e53b496-0a87-460b-b9e9-f955855c8216)

A continuacion se muestra la informacion que debe tener el primer abonado. Los siguientes abonados seran similares:

![Screenshot from 2024-08-02 15-58-09](https://github.com/user-attachments/assets/a9a70ca0-3711-4d5d-86e5-8953beab84d0)
![Screenshot from 2024-08-02 15-58-27](https://github.com/user-attachments/assets/e58f7b4e-44dd-4337-a32c-e09611ae6126)
![Screenshot from 2024-08-02 15-58-44](https://github.com/user-attachments/assets/8c49844b-4e95-4497-aa58-f875e8fe5f91)
![Screenshot from 2024-08-02 15-58-57](https://github.com/user-attachments/assets/688720c1-f19f-428c-b796-e583ab3d3843)
![Screenshot from 2024-08-02 15-59-11](https://github.com/user-attachments/assets/455ae30c-eb82-4e66-98aa-a8ef61b5e5fa)
![Screenshot from 2024-08-02 15-59-25](https://github.com/user-attachments/assets/63f546d4-5c9a-4a71-8fed-2aa734693849)
![Screenshot from 2024-08-02 15-59-35](https://github.com/user-attachments/assets/7abeb3ef-4d7b-48e3-bace-a9483d7c282f)
![Screenshot from 2024-08-02 16-00-01](https://github.com/user-attachments/assets/6d8cb6c7-5ab5-4746-903a-0d18f874220b)

Hemos finalizado la configuracion de los abonados en open5GS.

![Screenshot from 2024-08-02 16-02-10](https://github.com/user-attachments/assets/0d9b7bf8-2ae1-4eab-8d63-349888265507)

# 12. Ingresar al API del HSS para configurar los APNs, AUCs, Subscribers y ims_subscribers:

![Screenshot from 2024-08-02 16-03-39](https://github.com/user-attachments/assets/3a51e1f8-3403-4317-af40-ea00d2e9e98e)

La configuracion de los APNs son los siguientes
```shell
[
  {
    "apn": "internet",
    "pgw_address": "string",
    "charging_characteristics": "stri",
    "apn_ambr_ul": 0,
    "arp_priority": 0,
    "arp_preemption_capability": true,
    "charging_rule_list": "string",
    "ip_version": 0,
    "apn_id": 1,
    "sgw_address": "string",
    "apn_ambr_dl": 0,
    "qci": 0,
    "arp_preemption_vulnerability": true,
    "last_modified": "2024-07-11T15:18:10Z"
  },
  {
    "apn": "ims",
    "pgw_address": "string",
    "charging_characteristics": "stri",
    "apn_ambr_ul": 0,
    "arp_priority": 0,
    "arp_preemption_capability": true,
    "charging_rule_list": "string",
    "ip_version": 0,
    "apn_id": 2,
    "sgw_address": "string",
    "apn_ambr_dl": 0,
    "qci": 0,
    "arp_preemption_vulnerability": true,
    "last_modified": "2024-07-11T15:22:54Z"
  }
]
```
La configuracion de los AUCs es la siguiente:
```shell
[
{
  "auc_id": 1,
  "ki": "5BAD8598D1F631E3ED76F9333B8AA26F",
  "opc": "BA5205DDC6FCA1DF6B83A1CC69859514",
  "amf": "8000",
  "sqn": 0,
  "iccid": "8988211000000543515",
  "imsi": "001010000010001",
  "batch_name": "string",
  "sim_vendor": "string",
  "esim": true,
  "lpa": "string",
  "pin1": "string",
  "pin2": "string",
  "puk1": "string",
  "puk2": "string",
  "kid": "string",
  "psk": "string",
  "des": "string",
  "adm1": "string",
  "misc1": "string",
  "misc2": "string",
  "misc3": "string",
  "misc4": "string"
  },
  {
{
  "auc_id": 2,
  "ki": "DA4EDB6503743D404DA2F91A4446C26F",
  "opc": "1CFA68FDE88DCA322C1BF33D0F2709A0",
  "amf": "8000",
  "sqn": 0,
  "iccid": "8988211000000543523",
  "imsi": "001010000010002",
  "batch_name": "string",
  "sim_vendor": "string",
  "esim": true,
  "lpa": "string",
  "pin1": "string",
  "pin2": "string",
  "puk1": "string",
  "puk2": "string",
  "kid": "string",
  "psk": "string",
  "des": "string",
  "adm1": "string",
  "misc1": "string",
  "misc2": "string",
  "misc3": "string",
  "misc4": "string"
  },
  {
    "iccid": "8988211000000543507",
    "puk1": "string",
    "misc2": "string",
    "imsi": "001010000010003",
    "puk2": "string",
    "misc3": "string",
    "auc_id": 3,
    "batch_name": "string",
    "misc4": "string",
    "sim_vendor": "string",
    "last_modified": "2024-08-02T20:12:57Z",
    "esim": true,
    "amf": "8000",
    "lpa": "string",
    "sqn": 0,
    "pin1": "string",
    "misc1": "string",
    "pin2": "string"
  },
  {
    "iccid": "8988211000000543534",
    "puk1": "string",
    "misc2": "string",
    "imsi": "001010000010004",
    "puk2": "string",
    "misc3": "string",
    "auc_id": 4,
    "batch_name": "string",
    "misc4": "string",
    "sim_vendor": "string",
    "last_modified": "2024-08-02T17:31:48Z",
    "esim": true,
    "amf": "8000",
    "lpa": "string",
    "sqn": 0,
    "pin1": "string",
    "misc1": "string",
    "pin2": "string"
  }
]
```

La configuracion de los subscribers es la siguiente:

```shell
[
  {
    "subscriber_id": 1,
    "enabled": true,
    "default_apn": 1,
    "msisdn": "10001",
    "ue_ambr_ul": 0,
    "subscribed_rau_tau_timer": 0,
    "serving_mme": "string",
    "serving_mme_realm": "string",
    "last_modified": "2024-07-11T15:58:54Z",
    "auc_id": 1,
    "imsi": "001010000010001",
    "apn_list": "1,2",
    "ue_ambr_dl": 0,
    "nam": 0,
    "serving_mme_timestamp": "2024-07-11 15:48:06",
    "serving_mme_peer": "string"
  },
  {
    "subscriber_id": 2,
    "enabled": true,
    "default_apn": 1,
    "msisdn": "10002",
    "ue_ambr_ul": 0,
    "subscribed_rau_tau_timer": 0,
    "serving_mme": "string",
    "serving_mme_realm": "string",
    "last_modified": "2024-07-11T17:34:16Z",
    "auc_id": 2,
    "imsi": "001010000010002",
    "apn_list": "1,2",
    "ue_ambr_dl": 0,
    "nam": 0,
    "serving_mme_timestamp": "2024-07-11 15:48:06",
    "serving_mme_peer": "string"
  },
  {
    "subscriber_id": 3,
    "enabled": true,
    "default_apn": 1,
    "msisdn": "10003",
    "ue_ambr_ul": 0,
    "subscribed_rau_tau_timer": 0,
    "serving_mme": null,
    "serving_mme_realm": null,
    "last_modified": "2024-08-02T17:43:08Z",
    "auc_id": 3,
    "imsi": "001010000010003",
    "apn_list": "1,2",
    "ue_ambr_dl": 0,
    "nam": 0,
    "serving_mme_timestamp": null,
    "serving_mme_peer": null
  },
  {
    "subscriber_id": 4,
    "enabled": true,
    "default_apn": 1,
    "msisdn": "10004",
    "ue_ambr_ul": 0,
    "subscribed_rau_tau_timer": 0,
    "serving_mme": null,
    "serving_mme_realm": null,
    "last_modified": "2024-08-02T17:43:33Z",
    "auc_id": 4,
    "imsi": "001010000010004",
    "apn_list": "1,2",
    "ue_ambr_dl": 0,
    "nam": 0,
    "serving_mme_timestamp": null,
    "serving_mme_peer": null
  }
]

```

La configuracion de los ims_subscribers en la siguiente:

```shell
[
  {
    "msisdn": "10001",
    "imsi": "001010000010001",
    "sh_profile": "string",
    "scscf_timestamp": "2024-08-02 16:46:14",
    "scscf_peer": "scscf.ims.mnc001.mcc001.3gppnetwork.org;hss.ims.mnc001.mcc001.3gppnetwork.org",
    "msisdn_list": "[10001]",
    "ims_subscriber_id": 1,
    "ifc_path": "default_ifc.xml",
    "scscf": "sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060",
    "scscf_realm": "ims.mnc001.mcc001.3gppnetwork.org",
    "last_modified": "2024-08-02T15:25:09Z"
  },
  {
    "msisdn": "10002",
    "imsi": "001010000010002",
    "sh_profile": "string",
    "scscf_timestamp": "2024-08-02 15:06:04",
    "scscf_peer": "scscf.ims.mnc001.mcc001.3gppnetwork.org;hss.ims.mnc001.mcc001.3gppnetwork.org",
    "msisdn_list": "[10002]",
    "ims_subscriber_id": 2,
    "ifc_path": "default_ifc.xml",
    "scscf": "sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060",
    "scscf_realm": "ims.mnc001.mcc001.3gppnetwork.org",
    "last_modified": "2024-08-02T15:27:34Z"
  },
  {
    "msisdn": "10003",
    "imsi": "001010000010003",
    "sh_profile": "string",
    "scscf_timestamp": "2024-08-02 15:06:04",
    "scscf_peer": "scscf.ims.mnc001.mcc001.3gppnetwork.org;hss.ims.mnc001.mcc001.3gppnetwork.org",
    "msisdn_list": "[10003]",
    "ims_subscriber_id": 3,
    "ifc_path": "default_ifc.xml",
    "scscf": "sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060",
    "scscf_realm": "ims.mnc001.mcc001.3gppnetwork.org",
    "last_modified": "2024-08-02T17:35:45Z"
  },
  {
    "msisdn": "10004",
    "imsi": "001010000010004",
    "sh_profile": "string",
    "scscf_timestamp": "2024-08-02 15:06:04",
    "scscf_peer": "scscf.ims.mnc001.mcc001.3gppnetwork.org;hss.ims.mnc001.mcc001.3gppnetwork.org",
    "msisdn_list": "[10004]",
    "ims_subscriber_id": 4,
    "ifc_path": "default_ifc.xml",
    "scscf": "sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060",
    "scscf_realm": "ims.mnc001.mcc001.3gppnetwork.org",
    "last_modified": "2024-08-02T17:35:29Z"
  }
]
```

Para ingresar a configurarlos se debe hacer los siguiente: 

Configuracion de APNs:

![Screenshot from 2024-08-02 16-05-30](https://github.com/user-attachments/assets/e07d59f9-dabb-45b2-b787-c35be87214b1)
![Screenshot from 2024-08-02 16-15-42](https://github.com/user-attachments/assets/cc7ad27b-a9f5-4ca1-afcd-1286284ca63f)

Configuracion de AUCs:

![Screenshot from 2024-08-02 16-15-59](https://github.com/user-attachments/assets/32f5d881-d617-4bf6-9828-d46ac1e94060)
![Screenshot from 2024-08-02 16-16-08](https://github.com/user-attachments/assets/ce09f886-352f-4bbb-bbb4-11b21553c83e)

Configuracion de subscribers:

![Screenshot from 2024-08-02 16-16-22](https://github.com/user-attachments/assets/11f4bed5-cea1-4a63-b36a-3cc8de42950b)
![Screenshot from 2024-08-02 16-16-34](https://github.com/user-attachments/assets/01b83254-0656-4bc5-b924-61ff94fdade4)

y por ultimo configuracion de ims_subscribers:

![Screenshot from 2024-08-02 16-16-45](https://github.com/user-attachments/assets/d58a5653-9e35-4f7c-9c04-337dda8074e6)
![Screenshot from 2024-08-02 16-16-54](https://github.com/user-attachments/assets/0afd9743-ab2d-4fcc-afcb-0c18b58746fe)
# 13. Adicion de los nuevos abonadas en el OsmoHLR de portainer

```shell
root@osmohlr:/# telnet localhost 4258
Trying ::1...
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
Welcome to the OsmoHLR VTY interface

Copyright (C) 2016-2023 by Harald Welte, sysmocom s.f.m.c. GmbH
License AGPLv3+: GNU AGPL version 3 or later <http://gnu.org/licenses/agpl-3.0.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
OsmoHLR> enable
OsmoHLR# show subscribers all
ID     MSISDN        IMSI              IMEI              NAM
-----  ------------  ----------------  ----------------  -----
1      10001         001010000010001    -------------    CSPS  
2      10002         001010000010002    -------------    CSPS 
 Subscribers Shown: 2
OsmoHLR# subscriber imsi 001010000010003 create
% Created subscriber 001010000010003
    ID: 3
    IMSI: 001010000010003
    MSISDN: none
OsmoHLR# show subscribers all                  
ID     MSISDN        IMSI              IMEI              NAM
-----  ------------  ----------------  ----------------  -----
1      10001         001010000010001    -------------    CSPS  
2      10002         001010000010002    -------------    CSPS  
3      none          001010000010003    -------------    CSPS  
 Subscribers Shown: 3
OsmoHLR# subscriber imsi 001010000010003 msisdn 10003 create
% Unknown command.
OsmoHLR# subscriber imsi 001010000010003 update msisdn 10003
% Updated subscriber IMSI='001010000010003' to MSISDN='10003'
OsmoHLR# show subscribers all                               
ID     MSISDN        IMSI              IMEI              NAM
-----  ------------  ----------------  ----------------  -----
1      10001         001010000010001    -------------    CSPS  
2      10002         001010000010002    -------------    CSPS  
3      10003         001010000010003    -------------    CSPS  
 Subscribers Shown: 3
OsmoHLR# subscriber imsi 001010000010004 create             
% Created subscriber 001010000010004
    ID: 4
    IMSI: 001010000010004
    MSISDN: none
OsmoHLR# subscriber imsi 001010000010004 update msisdn 10004
% Updated subscriber IMSI='001010000010004' to MSISDN='10004'
OsmoHLR# show subscribers all                               
ID     MSISDN        IMSI              IMEI              NAM
-----  ------------  ----------------  ----------------  -----
1      10001         001010000010001    -------------    CSPS  
2      10002         001010000010002    -------------    CSPS  
3      10003         001010000010003    -------------    CSPS  
4      10004         001010000010004    -------------    CSPS  
 Subscribers Shown: 4
OsmoHLR# 
OsmoHLR# 
```
![Screenshot from 2024-08-02 18-53-26](https://github.com/user-attachments/assets/ae0d695a-56de-472e-acd3-4192aca2f386)


# 14. Hemos configurado y desplegado todo lo necesario, ahora es tiempo de lanzar la estacion base 4G utilizando el ejecutable srsenb en la consola del contenedor srslte.
![Screenshot from 2024-08-02 16-39-12](https://github.com/user-attachments/assets/ccff1c70-db36-4e33-9a15-4318b04e46de)

```shell
root@srsenb:/# srsenb
Active RF plugins: libsrsran_rf_uhd.so libsrsran_rf_zmq.so
Inactive RF plugins: 
---  Software Radio Systems LTE eNodeB  ---

Couldn't open , trying /root/.config/srsran/enb.conf
Couldn't open /root/.config/srsran/enb.conf either, trying /etc/srsran/enb.conf
Reading configuration file /etc/srsran/enb.conf...
WARNING: cpu0 scaling governor is not set to performance mode. Realtime processing could be compromised. Consider setting it to performance mode before running the application.

Built in Release mode using commit 4eb990c9c on branch HEAD.

Opening 1 channels in RF device=default with args=default
Supported RF device list: UHD zmq file
Trying to open RF device 'UHD'
[INFO] [UHD] linux; GNU C++ version 9.4.0; Boost_107100; UHD_4.7.0.0-0ubuntu1~focal1
[INFO] [LOGGING] Fastpath logging disabled at runtime.
Opening USRP channels=1, args: type=b200,master_clock_rate=23.04e6
[INFO] [UHD RF] RF UHD Generic instance constructed
[INFO] [B200] Detected Device: B200mini
[INFO] [B200] Operating over USB 3.
[INFO] [B200] Initialize CODEC control...
[INFO] [B200] Initialize Radio control...
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Asking for clock rate 23.040000 MHz... 
[INFO] [B200] Actually got clock rate 23.040000 MHz.
RF device 'UHD' successfully opened

==== eNodeB started ===
Type <t> to view trace
Setting frequency: DL=881.5 Mhz, UL=836.5 MHz for cc_idx=0 nof_prb=50
RACH:  tti=8531, cc=0, pci=1, preamble=41, offset=3, temp_crnti=0x46
User 0x46 connected
User 0x46 connected
RACH:  tti=1771, cc=0, pci=1, preamble=30, offset=0, temp_crnti=0x47
Disconnecting rnti=0x47.
RACH:  tti=4061, cc=0, pci=1, preamble=5, offset=3, temp_crnti=0x48
User 0x48 requesting RRC Reestablishment as 0x46. Cause: otherFailure
Disconnecting rnti=0x46.
User 0x48 connected
RACH:  tti=5071, cc=0, pci=1, preamble=14, offset=21, temp_crnti=0x49
RACH:  tti=5091, cc=0, pci=1, preamble=14, offset=40, temp_crnti=0x4a
Disconnecting rnti=0x49.
Disconnecting rnti=0x4a.
RACH:  tti=5181, cc=0, pci=1, preamble=3, offset=3, temp_crnti=0x4b
User 0x4b requesting RRC Reestablishment as 0x48. Cause: otherFailure
Disconnecting rnti=0x48.
User 0x4b connected
User 0x4b connected
```
Finalmente, revisamos nuestro telefono celular con la tarjeta SIM programada y la conectividad se observa en las siguientes imagenes.

![Screenshot_20240802_164428_Call settings](https://github.com/user-attachments/assets/b6cf4e10-a8a2-4b8f-a407-fa87a5bceceb)
![Screenshot_20240802_164324_Call settings](https://github.com/user-attachments/assets/a6e56223-accb-4ac3-b93d-1174e799f73a)


