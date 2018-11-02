# version actual 2.0
Basado en imagen de ubuntu 18.04

imagen router

    apt update
    apt upgrade
    apt install iproute2 
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install openssh-client
    apt install nano
    history -c
tamaño total: 

imagen cliente-cli

    apt update
    apt upgrade
    apt install iproute2 
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install openssh-client
    apt install nano
    ### Hasta acá imagen del router
    apt install elinks
    apt install curl
    apt install iputils-ping
    apt install smbclient
    apt install isc-dhcp-client
    crear archivo /etc/dhcp/dhclient-exit-hooks.d/mv
    crear archivo /etc/dhcp/dhclient-enter-hooks.d/mv
    ambos contenidos
        #!/bin/bash
        ORIGEN=`ls -t /etc/resolv.conf* | head -n1`
        cp $ORIGEN /etc/resolv.conf
    history -c
tamaño total: 

imagen cliente

    apt update
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install tcpdump
    apt install openssh-client
    apt install nano
    apt install elinks
    apt install curl
    apt install iputils-ping
    apt install smbclient
    apt install isc-dhcp-client
    crear archivo /etc/dhcp/dhclient-exit-hooks.d/mv
    crear archivo /etc/dhcp/dhclient-enter-hooks.d/mv
    ambos contenidos
        #!/bin/bash
        ORIGEN=`ls -t /etc/resolv.conf* | head -n1`
        cp $ORIGEN /etc/resolv.conf
    ### Hasta acá imagen del cliente-cli
    apt install wireshark
    opciones de navegador :
        dillo            4 Gb.
        konqueror        1 Gb.
        falkon           763 Mb.
        epiphany-browser 562 Mb.
        chromium-browser 537 Mb
        qupzilla         463 Mb.
        **firefox**        203 Mb.
        hv3              240 Mb.
    opciones de cliente de correo:
        kmail           720Mb.
        evolution       179Mb.
        geary           132Mb.
        **claws-mail**    66 Mb.
        bsd-mailx       4.7 Mb.
    history -c

tamaño total: 911Mb

imagen servidor

    apt update
    apt install vim
    apt install ssh ?
    apt install todos los demas serivdores
    apt install iptables
    apt install rsyslog
    apt install ethtool
    apt install elinks
    .vimrc set bg=dark -> 1.3
    agregar dos lineas a /etc/mail/sendmail.cf -> 1.3
        FEATURE(accept_unqualified_senders)dnl
        FEATURE(accept_unresolvable_domains)dnl
    sacar la palabra dns en el archivo /etc/nsswitch.conf -> 1.3
    sacar ultima linea en /etc/mail/local-host-names -> 1.3
    en el archivo /etc/dovecot/conf.d/10-aut.conf -> 1.3
        disable_plaintext_auth = no
    en /etc/bind/named.conf.options modificado -> 1.3
        listen-on { 127.0.0.1; };
        listen-on-v6 { ::1; };

