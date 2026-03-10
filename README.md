# Docker Swarm Cluster with Vagrant

This project demonstrates how to create a Docker Swarm cluster using Vagrant and VirtualBox.

## Architecture

Manager Node
Worker Node

## Technologies

- Docker
- Docker Swarm
- Vagrant
- VirtualBox
- Linux (Ubuntu)

## Setup

Clone repository

git clone https://github.com/yourusername/docker-swarm-vagrant-cluster.git

Start VMs

vagrant up

SSH into manager

vagrant ssh manager

Initialize swarm

docker swarm init --advertise-addr ip address

Join worker node.

## Example deployment

docker service create --name nginx --replicas 3 -p 8080:80 nginx
