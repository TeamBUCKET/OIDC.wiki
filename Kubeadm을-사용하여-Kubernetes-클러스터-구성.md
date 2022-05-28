### Kubeadm을 사용하여 Kubernetes 클러스터 구성
1. Linux 서버 3대 사용(AWS Linux 3 서버 사용)  

2. 세 개의 노드 모두에서 이 단계를 반복

모든 노드에 도커 설치
```
sudo yum install docker -y
sudo service docker start
sudo chkconfig docker on
```
    
도커 그룹에 현재 사용자 추가(선택 사항)
```
  sudo usermod -aG docker $USER
```
```
  sudo service docker start 
```
메모리 스왑 사용 안하도록 설정
```
  sudo swapoff -a
```
재부팅 후에도 스왑이 사용되지 않도록 fstab을 업데이트
```
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab 
```
SELinux를 허용 모드로 설정(효과적으로 비활성화)
```
      sudo setenforce 0
      sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
```
세 노드에 모두 kubahemn, kubectl, kubectl 설치
```
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF
sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```
3. 마스터 노드에서 kubernetes 클러스터 초기화(마스터에서만 실행)
```
sudo kubeadm init
```
4. 다음 설정을 수행하여 Kubernetes 클러스터 사용을 시작(마스터에 대해서만 실행).  
```
mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

5. 포드 네트워크 추가 기능 추가(마스터에서만 실행)
```
kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
```
6. kubaidm 명령어를 메모하고 모든 작업자에게 실행
```
  Run this command(replace with your command) on every node to join the cluster

  sudo kubeadm join 172.31.44.226:6443 --token f6o4a3.jdagdd4e2h8xhzy1 \
    --discovery-token-ca-cert-hash sha256:d0528baca6a2cf15bfece995d7df6f5d018b233b54251716ce2fd984148ba6d6
```
7. 클러스터의 노드 목록 가져오기(마스터에서 실행)
```
kubectly get nodes
```