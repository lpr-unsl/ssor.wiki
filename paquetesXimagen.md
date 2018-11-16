# version actual 2.0
Basado en imagen de ubuntu 18.04

## LPR

ubuntu 18.04 server sin nada

    revisar iptables FORWARD ACCEPT antes que nada
    instalacion docker-ce
    X
    xhost +
    apt install wireshark
    smb server
    apt install vsftpd
    apt install telnetd
    agregar entrada en /etc/inetd.conf
    telnet          stream  nowait  tcp     root    /usr/sbin/in.telnetd
    apt install nfs-kernel-server
    apt install nfs-common
    apt install openssh-server
    apt install git
    apt install samba (para el practico de squid)
    apt install smbclient
    apt install cifs-utils
    modificar iptables si no se arreglo antes ....
    systemback

## imagen router

    apt update
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
    apt autoremove
    history -c
tamaño total: 146MB

## imagen cliente-cli

    apt update
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
    ### Hasta acá imagen del router
    apt install elinks
    apt install curl
    apt install smbclient
    apt install cifs-utils
    apt install bind9-host
    apt install isc-dhcp-client
    crear archivo /etc/dhcp/dhclient-exit-hooks.d/mv
    crear archivo /etc/dhcp/dhclient-enter-hooks.d/mv
    permisos ejecucion, ambos contenidos
        #!/bin/bash
        ORIGEN=`ls -t /etc/resolv.conf* | head -n1`
        cp $ORIGEN /etc/resolv.conf
    apt autoremove
    history -c
tamaño total: 328MB

## imagen cliente

    apt update
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
    apt install elinks
    apt install curl
    apt install smbclient
    apt install cifs-utils
    apt install bind9-host
    apt install isc-dhcp-client
    crear archivo /etc/dhcp/dhclient-exit-hooks.d/mv
    crear archivo /etc/dhcp/dhclient-enter-hooks.d/mv
    permisos ejecucion, ambos contenidos
        #!/bin/bash
        ORIGEN=`ls -t /etc/resolv.conf* | head -n1`
        cp $ORIGEN /etc/resolv.conf
    ### Hasta acá imagen del cliente-cli
    apt install dillo
    apt install claws-mail
    copiar un par de archivos pdf, mp3 o png en /root
    apt autoremove  
    history -c

tamaño total: 528MB

## imagen servidor
    apt update
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install rsyslog (para ver los errores de los servicios en el log)
    apt install ethtool
    apt install tcpdump
    apt install iputils-ping
    apt install vim
    .vimrc set bg=dark -> 1.3
    apt install nano
    apt install less
    apt install openssh-client
    apt install openssh-server
    # dhcp
    apt install isc-dhcp-server
    apt install isc-dhcp-relay
    # dns
    apt install bind9
    en /etc/bind/named.conf.options modificado -> 1.3
        listen-on { 127.0.0.1; };
        listen-on-v6 { ::1; };
    apt install bind9-host
    #http
    apt install apache2
    copiar un archivo mp3 ...luego lo usara squid
    #smtp
    apt install sendmail
    apt install mutt
    agregar dos lineas a /etc/mail/sendmail.mc -> 1.3
        FEATURE(accept_unqualified_senders)dnl
        FEATURE(accept_unresolvable_domains)dnl
    sacar ultima linea en /etc/mail/local-host-names -> 1.3
    apt install dovecot-pop3d
    en el archivo /usr/share/dovecot/conf.d/10-auth.conf
        disable_plaintext_auth = no
    #vpn
    apt install openvpn
    copiar todos los directorios de la version anterior a /usr/share/doc/openvpn/examples
    deszipear /usr/share/doc/openvpn/examples/sample-keys/server.crt.gz
    deszipear /usr/share/doc/openvpn/examples/sample-keys/client.crt.gz
    deszipear /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz
    #proxy
    apt install squid
    sacar la palabra dns en el archivo /etc/nsswitch.conf -> 1.3
    #squid se corre en lpr
    apt autoremove
    history -c

tamaño total: 397MB