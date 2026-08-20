# Runbook: Kubernetes on VMware — Local Cluster 

**Author**: CCL

# Environment

Cluster layout

| Hostname     | Role          | vCPU | RAM  | Disk |
|--------------|---------------|------|------|------|
| k8s-master   | control-plane | 2    | 2GB  | 30GB |
| k8s-worker1  | worker        | 2    | 2GB  | 30GB |
| k8s-worker2  | worker        | 2    | 2GB  | 30GB |

# Architecture

3-node kubeadm cluster on local VMware VMs, running a sample app to demo Deployments, Services, and scaling.

Ubuntu Server on all three VMs, on the same VMware virtual network (bridged, or a NAT network with a static-IP DHCP reservation range) so they can reach each other and can reach the NodePort from local machine.

# Step 1 — Base VM prep (run on ALL 3 VMs)

// Set static IP via netplan (adjust interface name, e.g. ens160/eth0)

    sudo hostnamectl set-hostname k8s-master   # or k8s-worker1 / k8s-worker2

// Disable swap (required by kubelet)

    sudo swapoff -a
    sudo sed -i '/ swap / s/^/#/' /etc/fstab

// Load required kernel modules

    vi <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    overlay
    br_netfilter
    EOF

    sudo modprobe overlay
    sudo modprobe br_netfilter

// Sysctl params for networking

    vi <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-iptables  = 1
    net.bridge.bridge-nf-call-ip6tables = 1
    net.ipv4.ip_forward                 = 1
    EOF

    sudo sysctl --system

Add all 3 hostnames/IPs to /etc/hosts on every VM:

    sudo tee -a /etc/hosts <<EOF
    192.168.xxx.xxx k8s-master
    192.168.xxx.xxx k8s-worker1
    192.168.xxx.xxx k8s-worker2
    EOF

# Step 2 — Install containerd (ALL 3 VMs)

    sudo apt update
    sudo apt install -y containerd
    sudo mkdir -p /etc/containerd
    containerd config default | sudo tee /etc/containerd/config.toml
    
    // Enable systemd cgroup driver (required for kubelet compatibility)

        sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
        sudo systemctl restart containerd
        sudo systemctl enable containerd

# Step 3 — Install kubeadm, kubelet, kubectl (ALL 3 VMs)

    sudo apt install -y apt-transport-https ca-certificates curl gpg

    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \ sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \ sudo tee /etc/apt/sources.list.d/kubernetes.list

    sudo apt update
    sudo apt install -y kubelet kubeadm kubectl
    sudo apt-mark hold kubelet kubeadm kubectl

# Step 4 — Initialize the control plane (k8s-master ONLY)

    sudo kubeadm init \ --apiserver-advertise-address=192.168.xxx.xxx \ --pod-network-cidr=10.244.0.0/16

This prints a kubeadm join ... command at the end — copy and run it on both workers in Step 6.

Then, as normal (non-root) user on k8s-master:

    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config

Verify:

kubectl get nodes

// k8s-master should show status "NotReady" until the CNI is installed

# Step 5 — Install the CNI: Flannel (k8s-master ONLY)

    kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

Wait a minute, then:

    kubectl get pods -n kube-flannel
    kubectl get nodes

// k8s-master should now show "Ready"

# Step 6 — Join the workers (k8s-worker1 AND k8s-worker2)

Run the exact command kubeadm printed in Step 4, prefixed with sudo, e.g.:

    sudo kubeadm join 192.168.xxx.xxx:6443 --token <token> \ --discovery-token-ca-cert-hash sha256:<hash>

Lost the token? Regenerate it from k8s-master:

    kubeadm token create --print-join-command

Back on k8s-master, confirm all 3 nodes are Ready:

    kubectl get nodes -o wide

# Step 7 — Deploy the sample app

Create hello-deployment.yaml on k8s-master:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
        name: hello-web
    spec:
        replicas: 3
        selector:
            matchLabels:
            app: hello-web
    template:
        metadata:
        labels:
            app: hello-web
        spec:
            containers:
            - name: hello-web
                image: nginxdemos/hello
                ports:
                - containerPort: 80
    ---
    apiVersion: v1
    kind: Service
    metadata:
        name: hello-web-svc
    spec:
        type: NodePort
        selector:
            app: hello-web
        ports:
        - port: 80
            targetPort: 80
            nodePort: 30080

Apply it:

    kubectl apply -f hello-deployment.yaml
    kubectl get pods -o wide
    kubectl get svc hello-web-svc

# Step 8 — Demo

From any machine that can reach the VM network:

    curl http://192.168.xxx.xxx:30080
    curl http://192.168.xxx.xxx:30080
    curl http://192.168.xxx.xxx:30080

Every response shows the pod hostname/IP that served it — run curl a handful of times in a loop and point out that requests land on different pods:

    for i in {1..6}; do curl -s http://192.168.xxx.xxx:30080 | grep -i "Server name"; done

Scaling demo

    kubectl scale deployment hello-web --replicas=5
    kubectl get pods -o wide -w   // watch new pods come up

Self-healing demo:

    kubectl delete pod <pick-one-from-get-pods>
    kubectl get pods -o wide -w   // watch Kubernetes recreate it automatically

# Talking points

- **Provisioning → orchestration → workload**: VMware VMs → kubeadm bootstrap → Deployment/Service, mirrors real infra rollout sequencing.

- **Why kubeadm over k3s/minikube** : shows understanding of the actual control-plane components (etcd, API server, scheduler, controller-manager) rather than a black-box distro.

- **NodePort vs Ingress**: NodePort is used for simplicity; in a production setup, front this with an Ingress controller (Nginx Ingress) and TLS.

- **Self-healing and scaling**: the two most tangible "why Kubernetes" answers — the ReplicaSet controller keeps desired state, unlike a manually managed VM or systemd service.

# Troubleshooting notes

- kubeadm join fails → token expires after 24h; regenerate with kubeadm token create --print-join-command on master.