# Setup Kubernetes Cluster Setelah Inisialisasi Terraform

Setelah proses inisialisasi Terraform selesai, lakukan langkah-langkah berikut untuk mengkonfigurasi Kubernetes cluster.

---

## 1. Masuk ke Master Node

Login ke server master melalui SSH.

---

## 2. Load Kernel Module

Buat file konfigurasi module:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Load module:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

---

## 3. Aktifkan IP Forwarding

Buat file konfigurasi sysctl:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```

---

## 4. Apply Perubahan Tanpa Reboot

```bash
sudo sysctl --system
```

---

## 5. Inisialisasi kubeadm pada Master

> Jangan lupa copy **join command** yang muncul setelah perintah ini dijalankan.

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

---

## 6. Buat Folder `.kube` di Home Directory User Ubuntu

```bash
mkdir -p $HOME/.kube
```

---

## 7. Copy File Config ke Folder User

```bash
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

---

## 8. Ubah Kepemilikan File

Agar user `ubuntu` bisa mengakses tanpa sudo:

```bash
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## 9. Install Calico Network Plugin

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

---

## 10. Cek Status Master Node

```bash
kubectl get node
```

Jika status **Ready** berarti berhasil.
Jika **NotReady**, tunggu ±5 menit lalu cek kembali.

---

# Konfigurasi Worker Nodes

## 11. Pada worker-01

- Lakukan langkah **Load Kernel Module** (Step 2)
- Lakukan langkah **Aktifkan IP Forwarding** (Step 3)
- Jalankan **join command** yang sudah dicopy dari master

---

## 12. Pada worker-02

- Lakukan langkah **Load Kernel Module** (Step 2)
- Lakukan langkah **Aktifkan IP Forwarding** (Step 3)
- Jalankan **join command** yang sudah dicopy dari master

---

## 13. Verifikasi Seluruh Node (Di Master)

```bash
kubectl get node
```

Jika berhasil semua node termasuk master akan tampil
| Node Name | Status | Role |
|-----------------|--------|----------------|
| k8s-master | Ready | control-plane |
| k8s-worker-01 | Ready | worker |
| k8s-worker-02 | Ready | worker |

---

Cluster Kubernetes berhasil dikonfigurasi.
