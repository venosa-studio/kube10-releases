<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img alt="kube10, a desktop GUI for Kubernetes clusters" src=".github/assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/venosa-studio/kube10-releases/releases/latest"><b>Latest release</b></a> ·
  <a href="https://kube10.com">kube10.com</a> ·
  <a href="https://apps.apple.com/app/kube10/id6804849405">App Store</a> ·
  <a href="#installing">Installing</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#how-kube10-connects">How it connects</a>
</p>

kube10 is a free app for working with Kubernetes. Open your kubeconfig and it shows your clusters as they are right now:
workloads, nodes, events, logs and how everything connects. When you change something, kube10 sends it to the API server as a
dry run first and shows you the result before anything is applied.

<p><img src=".github/assets/overview.png" alt="kube10 overview: CPU, memory, pod and node gauges with five-minute history, node capacity bars and recent warning events" width="100%"></p>

## Download

These links always lead to the newest version. Older ones are in the
[list of releases](https://github.com/venosa-studio/kube10-releases/releases).

| Platform                  | File                                                                                                                               | Notes                                             |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **macOS** · Apple silicon | [`kube10-mac-arm64.dmg`](https://github.com/venosa-studio/kube10-releases/releases/latest/download/kube10-mac-arm64.dmg)           | Signed and notarized by Apple. No Intel build yet |
| **Windows** · x64         | [`kube10-windows-x64.exe`](https://github.com/venosa-studio/kube10-releases/releases/latest/download/kube10-windows-x64.exe)       | Not code-signed yet, see [Windows](#windows)      |
| **Linux** · x64           | [`kube10-linux-x64.AppImage`](https://github.com/venosa-studio/kube10-releases/releases/latest/download/kube10-linux-x64.AppImage) | Runs on most distributions                        |
| **Debian, Ubuntu** · x64  | [`kube10-linux-amd64.deb`](https://github.com/venosa-studio/kube10-releases/releases/latest/download/kube10-linux-amd64.deb)       | Installs with `apt`                               |
| **iPhone and iPad**       | [App Store](https://apps.apple.com/app/kube10/id6804849405)                                                                        | With an app lock and push alerts                  |
| **Android**               | [`.apk`](https://github.com/venosa-studio/kube10-releases/releases?q=android&expanded=true)                                        | Has its own releases in this repository           |

## A closer look

### Live lists

Every list is a Kubernetes watch, so changes show up as they happen. Filter any column, group pods by owner and pick the
columns you want.

<p><img src=".github/assets/pods.png" alt="Pods list with live status, readiness, restarts, CPU and memory usage" width="100%"></p>

### Relationship map

Follow an Ingress to its Services, workloads and Pods, and to the ConfigMaps and Secrets they use. Turn on _Only problems_ to
see what is broken.

<p><img src=".github/assets/map.png" alt="Relationship map linking an Ingress to its Services, Deployments, Pods, ConfigMaps and Secrets" width="100%"></p>

### Logs

Stream logs from any pod. Follow, search, format JSON, download, or read the previous run of a container that crashed.

<p><img src=".github/assets/logs.png" alt="Streaming logs for a Deployment with warning lines highlighted" width="100%"></p>

### Review before you apply

Edits go to the API server as a dry run first. You see exactly what will change, then decide.

<p><img src=".github/assets/diff.png" alt="Diff of a YAML edit waiting for approval, showing two changed lines" width="100%"></p>

## What it does

**Explore**

- Every context in your kubeconfig, each with its own connection, so one cluster going down leaves the others alone
- Live lists for every resource type, including custom resources with their own printer columns
- Overview of capacity, node health and recent warnings
- Search objects, resource types, pages and commands with <kbd>⌘ K</kbd> or <kbd>Ctrl K</kbd>
- Flux applications with their version, the way from source to cluster, and the reason when one is stuck
- Helm releases, read-only
- CPU and memory charts when Prometheus runs in the cluster
- A read-only sample cluster, to look around without one of your own

**Change safely**

- Edit YAML in a full editor, or apply several documents at once with server-side apply
- Create any kind of resource with a short form or as YAML
- Scale, restart, roll back, pause and resume workloads. Cordon and drain nodes, evict pods
- Delete one object or many. Volumes, and anything no controller would recreate, ask you to type a confirmation
- Actions your RBAC does not allow are turned off before you try them

**Debug**

- Exec into a container, or attach to its running process
- Port-forward to pods and services
- Open a debug shell on a node. kube10 removes it when you are done
- Follow the event stream across the cluster

**Never quietly stale**

- If the live connection drops, kube10 tells you and shows how old the data on screen is

Light, dark or system theme, English and Turkish, local time or UTC.

## Installing

### macOS

Open the `.dmg` and drag kube10 into Applications. The app is signed and notarized by Apple, so it opens without a Gatekeeper
warning.

### Windows

Run `kube10-windows-x64.exe`. The installer is not code-signed yet, so SmartScreen may show _Windows protected your PC_.
Choose **More info**, then **Run anyway**.

### Linux

AppImage:

```sh
chmod +x kube10-linux-x64.AppImage
./kube10-linux-x64.AppImage
```

Debian and Ubuntu:

```sh
sudo apt install ./kube10-linux-amd64.deb
```

## Updates

kube10 checks this repository when it starts and every four hours after that. New versions download in the background and
install when you quit. To install one right away, choose **Restart to update**. **Settings → Updates** shows your version and
has a **Check now** button.

> [!NOTE]
> Versions 0.5.1 and earlier cannot update themselves. Install the latest release by hand once. After that, updates arrive on
> their own.

## How kube10 connects

- It reads your kubeconfig: `~/.kube/config`, or any file you pick. You can switch files from the top bar.
- A small server inside the app listens only on `127.0.0.1` and talks straight to your clusters' API servers. Your kubeconfig
  and credentials never leave your machine.
- It uses your own credentials, so you can see and do exactly what your RBAC allows. Nothing more.
- There are no accounts and no telemetry. Apart from your clusters, the only network request of the desktop app is the update
  check to this repository.

<br>

<p align="center"><sub>This repository holds the installers and the update feed of kube10. Made by <a href="https://venosastudio.com">Venosa Studio</a></sub></p>
