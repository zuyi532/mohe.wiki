#!/bin/bash

set -e
set -u

function clean_iptables {
    echo '...clean iptables...'
    iptables -t nat -F
    iptables -t nat -X
    iptables -t nat -P PREROUTING ACCEPT
    iptables -t nat -P POSTROUTING ACCEPT
    iptables -t nat -P OUTPUT ACCEPT
    iptables -t mangle -F
    iptables -t mangle -X
    iptables -t mangle -P PREROUTING ACCEPT
    iptables -t mangle -P INPUT ACCEPT
    iptables -t mangle -P FORWARD ACCEPT
    iptables -t mangle -P OUTPUT ACCEPT
    iptables -t mangle -P POSTROUTING ACCEPT
    iptables -F
    iptables -X
    iptables -P FORWARD ACCEPT
    iptables -P INPUT ACCEPT
    iptables -P OUTPUT ACCEPT
    iptables -t raw -F
    iptables -t raw -X
    iptables -t raw -P PREROUTING ACCEPT
    iptables -t raw -P OUTPUT ACCEPT
}

function clean_k8s_node {
    echo '...clean master...'
    kubeadm reset

    systemctl stop kubelet 
    systemctl stop docker

    echo '...clean flannel config...'
    rm -rf /var/lib/cni/
    rm -rf /var/lib/kubelet/*
    rm -rf /run/flannel
    ifconfig cni0 down
    brctl delbr cni0
    ifconfig flannel.1 down
    ip link | grep cni && ip link delete cni0
    ip link | grep flannel.1 && ip link delete flannel.1

    clean_iptables

    systemctl start docker
    systemctl start kubelet 
}

kubectl delete -f kube-flannel.yml
sleep 3

nodes='k8s-node1 k8s-node2'
for n in $nodes;do
    echo "...clean node: ${n}..."
    kubectl drain $n --delete-local-data --force --ignore-daemonsets
    kubectl delete node $n 
    sleep 3 
    ssh root@$n '/usr/local/k8s/flannel/stop_k8s_kubeadm_node.sh'
    echo "..........node=$n done..........."
done

clean_k8s_node
