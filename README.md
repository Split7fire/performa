# Performa &nbsp; [![bluebuild build badge](https://github.com/split7fire/performa/actions/workflows/build.yml/badge.svg)](https://github.com/split7fire/performa/actions/workflows/build.yml)

**Performa** is a highly opinionated, custom operating system image built on top of the Cosmic desktop environment using the BlueBuild framework. It is tailored for maximum system responsiveness, streamlined developer experience (DX), and out-of-the-box hardware compatibility.

---

## 📦 Image Flavors

The project is automatically built and maintained in several variants to suit different hardware configurations and workflows:

### 🔹 Performa (Base Image)
The core lightweight image featuring essential system optimizations and desktop apps:
* **CPU Scheduler:** Configured with scx_bpfland (Auto mode) running via scx_loader (without scx-manager GUI to save space).
* **Networking:** `Tailscale` mesh VPN baked right into the system.
* **Kernel & Scheduling:** `Sched_ext` (Extensible Scheduler Class) support for maximum gaming and desktop responsiveness under load.
* **Package Management:** `Homebrew` (Brew) pre-configured to install CLI tools without mutating the read-only root filesystem.
* **Office Suite:** `LibreOffice` managed safely via Flatpak.

### 🔹 Performa-DX (Developer Experience)
Extends the base image with industry-standard development environments:
* **IDE:** `Visual Studio Code`.
* **Containers:** `Docker` engine configured and ready to use.

### 🔹 Performa-Nvidia
The base image bundled with legacy/specific **NVIDIA** proprietary drivers tailored for **Maxwell and Pascal** architectures (GTX 750 Ti, 9xx, 10xx series).

### 🔹 Performa-DX-Nvidia
The ultimate flavor combining all Developer Experience tools with Maxwell/Pascal NVIDIA driver support.

---

## 💿 Installation

### ISO Installation
You can clean-install the system by flashing [official Fedora Cosmic Atomic ISO image](https://fedoraproject.org/atomic-desktops/cosmic/)

To rebase an existing atomic Fedora installation to the latest build:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/split7fire/performa:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/split7fire/performa:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

## Develop

### Build locally
```
docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd)":/bluebuild \
  -w /bluebuild \
  ghcr.io/blue-build/cli:latest \
  bluebuild build ./recipes/performa.yml


```