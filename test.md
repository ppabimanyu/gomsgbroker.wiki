## Langkah-langkah Deployment REST API Golang ke GKE

### 1. Setup Google Cloud CLI

- **Google Cloud SDK (gcloud CLI) Terinstal:** Pastikan Anda sudah menginstal Google Cloud SDK di mesin lokal Anda. Jika belum, Anda bisa mengunduh dan menginstalnya dari [[situs resmi Google Cloud](https://cloud.google.com/sdk/docs/install)](https://cloud.google.com/sdk/docs/install).
- Setelah instalasi, inisialisasi `gcloud` CLI dengan menjalankan:
    
    ```bash
    gcloud init
    ```
    
- **`kubectl` Terinstal:** `kubectl` adalah alat baris perintah untuk berinteraksi dengan cluster Kubernetes. Biasanya, `kubectl`diinstal sebagai komponen dari Google Cloud SDK. Anda bisa menginstalnya secara terpisah atau memastikan sudah terinstal dengan perintah:BashJika Anda sudah menginstal `kubectl` secara manual (misalnya, menggunakan package manager sistem operasi Anda), itu juga bisa digunakan.
    
    ```bash
    gcloud components install kubectl
    ```
    
- **Project Google Cloud dan Cluster GKE:** Anda harus sudah memiliki project di Google Cloud dan cluster GKE yang aktif di dalamnya.
- **Autentikasi ke Google Cloud:** Pastikan Anda sudah login ke akun Google Cloud Anda melalui `gcloud` CLI:
    
    ```bash
    gcloud auth login
    ```
    
    mengatur project default Anda 
    
    ```bash
    gcloud config set project ID_PROJECT_ANDA
    ```
    
    Ganti `ID_PROJECT_ANDA` dengan ID project Google Cloud Anda.
    
- **Menghubungkan `kubectl` ke Cluster GKE:**
    
    Cara utama dan paling mudah untuk mengkonfigurasi `kubectl` agar terhubung ke cluster GKE Anda adalah dengan menggunakan perintah `gcloud container clusters get-credentials`. Perintah ini akan mengambil informasi autentikasi untuk cluster Anda dan secara otomatis mengkonfigurasi file `kubeconfig` di mesin lokal Anda.
    
    File `kubeconfig` (biasanya terletak di `~/.kube/config` pada Linux/macOS atau `%USERPROFILE%\.kube\config` pada Windows) adalah file yang digunakan `kubectl` untuk menemukan dan mengakses cluster Kubernetes.
    
    Berikut adalah perintahnya:
    
    ```bash
    gcloud container clusters get-credentials NAMA_CLUSTER --zone ZONA_CLUSTER --project ID_PROJECT_ANDA
    ```
    
    Mari kita pecah perintah ini:
    
    - **`gcloud container clusters get-credentials`**: Ini adalah perintah utama `gcloud` untuk mengambil kredensial cluster.
    - **`NAMA_CLUSTER`**: Ganti dengan nama cluster GKE Anda yang ingin diakses. Anda bisa melihat daftar cluster Anda di Google Cloud Console di bawah "Kubernetes Engine" > "Clusters" atau dengan perintah `gcloud container clusters list`.
    - **`-zone ZONA_CLUSTER`**: Ganti dengan zona tempat cluster GKE Anda berada (misalnya, `us-central1-a`, `asia-southeast1-b`).
        - Jika cluster Anda adalah cluster regional, gunakan flag `-region NAMA_REGION` sebagai gantinya (misalnya, `-region us-central1`).
        - Anda bisa menemukan informasi zona atau region cluster Anda di Google Cloud Console.
    - **`-project ID_PROJECT_ANDA`**: Ganti dengan ID project Google Cloud tempat cluster GKE Anda berada. Jika Anda sudah mengatur project default dengan `gcloud config set project`, flag ini bersifat opsional.
    
    **Contoh:**
    
    Jika nama cluster Anda adalah `my-gke-cluster`, berada di zona `asia-southeast1-a`, dan ID project Anda adalah `my-gcp-project-123`, perintahnya akan menjadi:
    
    ```bash
    gcloud container clusters get-credentials my-gke-cluster --zone asia-southeast1-a --project my-gcp-project-123
    ```
    
    **Apa yang Terjadi Setelah Menjalankan Perintah Ini?**
    
    1. `gcloud` akan mengambil detail endpoint cluster dan kredensial autentikasi (biasanya token akses sementara atau konfigurasi untuk mendapatkan token).
    2. Informasi ini akan ditambahkan sebagai *context* baru ke dalam file `kubeconfig` Anda.
    3. `kubectl` akan secara otomatis diatur untuk menggunakan *context* baru ini, yang berarti setiap perintah `kubectl`selanjutnya akan ditujukan ke cluster GKE Anda.
- **Verifikasi Koneksi:**
    
    Setelah menjalankan perintah `get-credentials`, Anda bisa memverifikasi bahwa `kubectl` sudah terkonfigurasi dengan benar dan dapat berkomunikasi dengan cluster GKE Anda. Coba jalankan beberapa perintah `kubectl` dasar:
    
    1. **Lihat context saat ini:**
    
    ```bash
    kubectl config current-context
    ```
    
    Outputnya seharusnya menunjukkan nama cluster GKE Anda.
    
    1. **Lihat node di cluster Anda:**
    
    ```bash
    kubectl get nodes
    ```
    
    Anda seharusnya melihat daftar node yang ada di cluster GKE Anda beserta statusnya.
    
    1. Lihat Pods (jika ada yang berjalan):
    
    ```bash
    kubectl get pods --all-namespaces
    ```
    

### 2. Persiapan Aplikasi Golang Anda 📦

- Pastikan aplikasi REST API Golang Anda sudah selesai dikembangkan dan berfungsi dengan baik.
- Sebaiknya aplikasi Anda sudah memiliki *dependency management* yang baik (misalnya menggunakan Go Modules).
- Pastikan aplikasi Anda bisa dikonfigurasi untuk *listening* pada *port* tertentu yang nantinya akan diekspos oleh Kubernetes.

### 3. Membuat Dockerfile 🐳

Dockerfile adalah *blueprint* untuk membuat Docker image aplikasi Anda. Berikut contoh Dockerfile sederhana untuk aplikasi Go:

```docker
# Build stage
FROM golang:1.24-alpine AS builder

WORKDIR /app

# Copy file go.mod dan go.sum untuk mengoptimalkan caching layer dependensi
COPY go.mod go.sum ./

RUN go mod download
RUN go mod verify

# Copy source code
COPY . .

# Build aplikasi Go
# -o /app/server akan menghasilkan binary bernama 'server' di direktori /app
# CGO_ENABLED=0 untuk static linking (penting untuk image alpine yang ringan)
# -ldflags="-w -s" untuk mengurangi ukuran binary (opsional)
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -a -installsuffix cgo -ldflags="-w -s" -o /app/server .

# Runtime stage
FROM alpine:3.21

WORKDIR /app

# Copy binary from builder
COPY --from=builder /app/server .
COPY .env .

# Expose port (optional, for documentation)
# EXPOSE 3000

CMD ["./server"]

```

**Penjelasan Dockerfile:**

- **Multi-stage build:** Menggunakan dua tahap (`builder` dan *final image*) untuk menghasilkan image yang lebih kecil. Tahap `builder` digunakan untuk kompilasi, dan *final image* hanya berisi *binary* yang sudah jadi.
- `WORKDIR`: Menentukan direktori kerja di dalam kontainer.
- `COPY`: Menyalin *file* dari *host* ke kontainer.
- `RUN go mod download`: Mengunduh dependensi.
- `RUN go build`: Mengkompilasi aplikasi Go Anda.
- `FROM alpine:3.21`: Menggunakan *base image* Alpine yang sangat ringan.
- `COPY --from=builder`: Menyalin *binary* dari tahap `builder`.
- `EXPOSE 3000`: Memberitahu Docker bahwa kontainer akan *listen* pada *port* 8080 (sesuaikan dengan *port* aplikasi Anda).
- `CMD ["./server"]`: Perintah yang akan dijalankan saat kontainer dimulai.

### **4. Build Docker Image:**

Buka terminal di direktori proyek Anda (yang berisi Dockerfile) dan jalankan:

```bash
docker build --no-cache --platform linux/amd64 -t LOKASI-docker.pkg.dev/ID_PROYEK_ANDA/NAMA_REPOSITORI_ANDA/NAMA_IMAGE_ANDA:TAG .
```

- `LOKASI`: Lokasi repositori Artifact Registry Anda (misalnya, `asia-southeast1`).
- `ID_PROYEK_ANDA`: ID Proyek Google Cloud Anda.
- `NAMA_REPOSITORI_ANDA`: Nama repositori yang Anda buat di langkah 1.
- `NAMA_IMAGE_ANDA`: Nama yang Anda inginkan untuk image Anda (misalnya, `api-server`, `frontend-app`).
- `TAG`: Versi atau label untuk image Anda (misalnya, `v1.0`, `latest`, `prod-release`).

example:

```bash
docker build --no-cache --platform linux/amd64 -t asia-southeast2-docker.pkg.dev/avid-stratum-460914-b9/restapi-go/restapi-go:1.0.0 .
```

### 5. Melakukan Push Image ke Artifact Registry

Setelah image berhasil di-build dan di-tag dengan benar, gunakan perintah `docker push` untuk mengunggahnya ke Artifact Registry.

```bash
docker push LOKASI-docker.pkg.dev/ID_PROYEK_ANDA/NAMA_REPOSITORI_ANDA/NAMA_IMAGE_ANDA:TAG
```

- `ID_PROYEK_ANDA`: ID unik untuk proyek Google Cloud Anda.
- `NAMA_REPOSITORI_ANDA`: Nama yang Anda pilih untuk repositori Docker di Artifact Registry (misalnya, `my-app-images`, `backend-services`).
- `LOKASI_ANDA`: Region atau multi-region tempat repositori Artifact Registry Anda dibuat (misalnya, `asia-southeast1`, `us-central1`, `europe-west1`).
- `NAMA_IMAGE_ANDA`: Nama spesifik untuk image aplikasi Anda (misalnya, `web-server`, `user-service`).
- `TAG`: Tag versi untuk image Anda (misalnya, `v1`, `v1.2.3`, `latest`, `stable`).

example:

```bash
docker push asia-southeast2-docker.pkg.dev/avid-stratum-460914-b9/restapi-go/restapi-go:1.0.0
```