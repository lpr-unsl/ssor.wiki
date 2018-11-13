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
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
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
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
    ### Hasta acá imagen del router
    apt install elinks
    apt install curl
    apt install iputils-ping
    apt install smbclient
    apt install bind9-host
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
    apt install iputils-ping
    apt install openssh-client
    apt install nano
    apt install less
    apt install elinks
    apt install curl
    apt install smbclient
    apt install bind9-host
    apt install isc-dhcp-client
    crear archivo /etc/dhcp/dhclient-exit-hooks.d/mv
    crear archivo /etc/dhcp/dhclient-enter-hooks.d/mv
    ambos contenidos
        #!/bin/bash
        ORIGEN=`ls -t /etc/resolv.conf* | head -n1`
        cp $ORIGEN /etc/resolv.conf
    ### Hasta acá imagen del cliente-cli
    apt install wireshark NOPI .... va el lpr
    opciones de navegador :
        **dillo**        4 Gb.
        midori           ? .. copiarlo de lpr?
        konqueror        1 Gb.
        falkon           763 Mb.
        epiphany-browser 562 Mb.
        chromium-browser 537 Mb
        qupzilla         463 Mb.
        firefox          203 Mb.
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
    apt upgrade
    apt install iproute2
    apt install net-tools (ifconfig)
    apt install telnet
    apt install netcat
    apt install iptables
    apt install rsyslog (para ver los errores de los servicios en el log)
    apt install ethtool
    ###apt install elinks por el momento NO lo instalare ... no creo que lo user el server
    apt install tcpdump
    apt install iputils-ping
    ###apt install vim es muy grande, NO lo instalaré .... todavía 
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
    #vpn

mmmmmmmmmmm    .vimrc set bg=dark -> 1.3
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

