Berikut versi Markdown yang sudah dirapikan, diperjelas tata bahasanya, dan lebih clean untuk dokumentasi internal kamu 👇

---

# 🚀 Integrasi Kubernetes (Self-Managed di AWS) dengan Mirantis Lens

Panduan ini digunakan untuk menghubungkan cluster Kubernetes self-managed di AWS EC2 ke:

> Lens Desktop (Mirantis Lens)

Metode yang digunakan:

- Regenerasi sertifikat API Server dengan tambahan SAN
- SSH Tunneling (lebih aman daripada membuka port 6443 ke publik)

---

# 🛠 1️⃣ Backup Sertifikat API Server Lama

Jalankan di **master node**:

```bash
sudo mv /etc/kubernetes/pki/apiserver.crt /tmp/
sudo mv /etc/kubernetes/pki/apiserver.key /tmp/
```

---

# 🔐 2️⃣ Generate Ulang Sertifikat dengan Tambahan SAN

Tambahkan:

- `127.0.0.1`
- Public IP Master Node

```bash
sudo kubeadm init phase certs apiserver \
  --apiserver-cert-extra-sans=127.0.0.1,52.77.209.11
```

Ganti `52.77.209.11` dengan **Public IP Master Node kamu**.

---

# 🔄 3️⃣ Restart API Server

Karena Kubernetes menggunakan static pod, cukup hapus pod-nya dan nanti akan otomatis dibuat ulang.

Cek pod:

```bash
sudo crictl pods | grep kube-apiserver
```

Restart kubelet jika diperlukan:

```bash
sudo systemctl restart kubelet
```

---

# ✅ 4️⃣ Verifikasi Sertifikat Baru

Pastikan SAN sudah mencantumkan IP yang baru:

```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A5 "Subject Alternative"
```

Harus muncul:

- `127.0.0.1`
- `<Public IP Master Node>`

Jika sudah muncul, sertifikat valid.

---

# 📂 5️⃣ Copy kubeconfig dari Master Node

Cek konfigurasi server:

```bash
cat ~/.kube/config | grep server
```

Salin isi file `~/.kube/config` ke laptop kamu dan simpan sebagai:

```bash
config-aws-k8s.yml
```

---

# 🔒 6️⃣ SSH Tunneling (Recommended & Secure)

Jalankan di **laptop kamu**:

```bash
ssh -i "lokasi/file.pem" \
  -L 6443:<PRIVATE_IP_MASTER>:6443 \
  ubuntu@<PUBLIC_IP_MASTER> -N
```

Contoh:

```bash
ssh -i "mykey.pem" \
  -L 6443:10.0.1.10:6443 \
  ubuntu@52.77.209.11 -N
```

Penjelasan:

- `-L 6443:PRIVATE_IP:6443` → Forward API Server ke localhost
- `-N` → Tidak menjalankan command, hanya tunneling

---

# ⚙️ 7️⃣ Edit kubeconfig untuk Lens

Buka file `config-aws-k8s.yml` dan ubah bagian:

```yaml
server: https://<PRIVATE_IP_MASTER>:6443
```

Menjadi:

```yaml
server: https://127.0.0.1:6443
```

---

# 🖥 8️⃣ Import ke Lens

1. Buka Lens Desktop
2. Add Cluster / Add New Connection
3. Pilih file `config-aws-k8s.yml`
4. Jika tidak ada error → seluruh asset Kubernetes akan tampil 🎉

---

# 🔥 Best Practice (Keamanan)

✅ Gunakan SSH Tunnel atau VPN
❌ Jangan buka port 6443 ke `0.0.0.0/0`

Untuk production environment, pertimbangkan:

- Bastion Host
- WireGuard VPN
- Private subnet only cluster

---

# 🎯 Hasil Akhir

Jika semua langkah benar:

✔ Nodes terlihat
✔ Pods terlihat
✔ Bisa exec shell
✔ Bisa port-forward
✔ Bisa monitoring dengan Lens

---

Kalau kamu mau, saya bisa buatkan versi dokumentasi yang lebih formal untuk kebutuhan SOP perusahaan kamu juga 👍
