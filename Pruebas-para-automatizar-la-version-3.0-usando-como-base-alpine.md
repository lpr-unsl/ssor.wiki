contenido Dockerfile de router

    FROM alpine
    LABEL mantainer=”ctaffer@unsl.edu.ar”
    ENV TERM xterm
    RUN apk update
    RUN apk add bash
    RUN apk add iproute2
    RUN apk add tcpdump
    RUN apk add openssh-client
    RUN apk add nano
    RUN apk add busybox-extras
    RUN echo  PS1='\h:\w\$ ' >> /etc/profile
    USER 0:0
    CMD /bin/bash


user$> docker build -t router:3.0 .

