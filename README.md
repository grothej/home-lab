# Home Lab

Personal project for repurposing my old ThinkPad and learning DevOps tools along
the way.

## Setup

### Hardware

- Lenovo ThinkPad L580 (20LWCTO1WW)

  |Resource Type|Details|
  |---|---|
  | CPU | Intel Core i3-8130U, 2 cores / 4 threads, 2.2 GHz base, 3.4 GHz max |
  | RAM | 7.5 GiB usable |
  | Swap | 4 GiB |
  | Disk | Samsung MZ7LN128 SATA SSD, 128 GB (119.2 GiB) |
  | GPU | Intel UHD Graphics 620 (integrated) |


### OS

  - Ubuntu 24.04.2 LTS

### Kubernetes

  - MicroK8s by Canonical `v1.36.2`

#### Addons

For available addons, have a look at https://canonical.com/microk8s/docs/addons

  - cert-manager
  - dns (CoreDNS)
  - ingress
  - hostpath-storage

### CD

  - Flux CD
