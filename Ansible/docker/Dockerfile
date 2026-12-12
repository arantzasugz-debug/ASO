FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# cron: necesario para practicar el módulo ansible.builtin.cron
# iproute2: comando ip, necesario para que Ansible obtenga los facts de red
RUN apt-get update && apt-get install -y \
    openssh-server \
    sudo \
    python3 \
    cron \
    iproute2 \
    && rm -rf /var/lib/apt/lists/*

# El usuario ubuntu ya existe en la imagen oficial; configuramos clave y sudo sin contraseña
RUN echo "ubuntu:ubuntu" | chpasswd && \
    usermod -aG sudo ubuntu && \
    echo "ubuntu ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Habilitar autenticación por contraseña para poder copiar la clave pública con ssh-copy-id
RUN mkdir -p /var/run/sshd && \
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22

# Arrancamos ssh y cron como servicios y mantenemos vivo el contenedor con sleep infinity
CMD ["bash", "-c", "service ssh start && service cron start && exec sleep infinity"]