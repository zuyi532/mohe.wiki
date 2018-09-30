#!/bin/bash

set -e
set -u

logfile='kubeadm_init.log'
master_ip=192.157.36.53
#master_ip=192.160.1.10


function wait_all_modules_up {
    local modules='kube-apiserver-k8s-master kube-scheduler-k8s-master kube-controller-manager-k8s-master'
    for m in $modules;do
        while [[ 1 ]];do 
            echo "waiting $m up..."
            kubectl -nkube-system get pods | grep $m | grep Running > /dev/null && break
            sleep 10
        done    
    done    
}

function enable_master_schedule_pods {
    kubectl taint nodes --all node-role.kubernetes.io/master-
}

function addon { 
    local dir=/root/ytj/test_case
    #kubectl create -f $dir/nginx_deployment.yml
    kubectl create -f $dir/kubernetes-dashboard.yaml
    kubectl create -f $dir/dashboard-admin.yaml
}

echo '...kubeadm init...'
#kubeadm init --kubernetes-version=v1.9.8 --pod-network-cidr=10.244.0.0/16 | tee $logfile
kubeadm init --kubernetes-version=v1.9.8 --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=$master_ip | tee $logfile

sleep 5

echo '...flannel init...'
#kubectl apply -f kube-flannel-rbac.yml
#sleep 2
kubectl apply -f kube-flannel.yml

st='NotReady'
while [[ $st != 'Ready' ]];do
    echo "...master not ready: status=$st"
    sleep 5 
    st=$(kubectl get nodes | grep k8s-master | awk '{print $2}')
done

cmd=$(grep 'kubeadm join' $logfile)
echo $cmd
nodes='k8s-node1 k8s-node2'
for n in $nodes;do
    echo "...kubeadm join: ${n}..."
    ssh root@$n "$cmd"
    echo "..........node=$n done..........."
done

wait_all_modules_up

#enable_master_schedule_pods

addon