# Clusters alternativos: kind e minikube

O caminho principal ([`GETTING_STARTED.md`](GETTING_STARTED.md)) usa k3s ou Docker Compose. Aqui estão os outros dois clusters locais em que o chart também roda. Crie o cluster, gere os segredos (passo 2 do guia principal) e continue em *Instalar o chart*.

## kind

```bash
kind create cluster --config orchestration/kind/cluster-config.yaml
```

O cluster tem um nó chamado `fiap-games`, com as portas 80 e 443 do host mapeadas e **sem o CNI padrão** (o `kindnet` ignora `NetworkPolicy`). O nó fica `NotReady` até instalar o Calico:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/v1_crd_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/custom-resources.yaml
kubectl wait --for=condition=ready pod -l k8s-app=calico-node -n calico-system --timeout=180s
kubectl get nodes        # espere Ready
```

O CIDR de pods do `custom-resources.yaml` (`192.168.0.0/16`) precisa bater com o `networking.podSubnet` do `cluster-config.yaml`; já batem.

## minikube

`minikube start --cni=calico` e `--set kong.expose.mode=nodePort` no `helm install`. A receita completa está no README do `orchestration`.

Depois, volte a [*Instalar o chart*](GETTING_STARTED.md#instalar-o-chart-k3s-kind-e-minikube).
