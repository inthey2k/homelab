# Installation von Rancher Desktop, kubectl und k9s

```console
Saschas-MacBook-Pro:homelab sascha$ brew install rancher-desktop kubectl k9s
```

- Anschließend überprüfen, ob alles läuft.
- Desktop über Application Menü in macOS starten
- kubectl testen mit:

```console
Saschas-MacBook-Pro:homelab sascha$ kubectl get pods -A
NAMESPACE     NAME                                      READY   STATUS      RESTARTS      AGE
kube-system   coredns-54996dc9b4-4rf9r                  1/1     Running     1 (61d ago)   63d
kube-system   helm-install-traefik-crd-fm7tx            0/1     Completed   0             63d
kube-system   helm-install-traefik-dfmch                0/1     Completed   2 (63d ago)   63d
kube-system   local-path-provisioner-77b9867795-h7lhm   1/1     Running     1 (61d ago)   63d
kube-system   metrics-server-6dc596dfb8-68drn           1/1     Running     1 (61d ago)   63d
kube-system   svclb-traefik-1a9e7a4b-fbgmm              2/2     Running     2 (61d ago)   63d
kube-system   traefik-59b7647586-56gxw                  1/1     Running     1 (61d ago)   63d
```

- k9s testen mit:

```console
Saschas-MacBook-Pro:~ sascha$ k9s
Context: rancher-desktop [RW]                     <0> all       <a>       Attach       <ctrl-k>  Kill            <o> Show Node             ____  __ ________
Cluster: rancher-desktop                          <1> default   <ctrl-d>  Delete       <l>       Logs            <f> Show PortForward     |    |/  /   __   \______
User:    rancher-desktop                                        <d>       Describe     <p>       Logs Previous   <t> Transfer             |       /\____    /  ___/
K9s Rev: v0.51.0                                                <e>       Edit         <shift-f> Port-Forward    <w> Warp To Namespace    |    \   \  /    /\___  \
K8s Rev: v1.36.4+k3s1                                           <?>       Help         <z>       Sanitize        <y> YAML                 |____|\__ \/____//____  /
CPU:     9%                                                     <shift-j> Jump Owner   <s>       Shell                                             \/           \/
MEM:     32%
┌────────────────────────────────────────────────────────────────────────── pods(all)[7] ───────────────────────────────────────────────────────────────────────────┐┐
│ NAMESPACE    NAME↑                                    PF READY STATUS     RESTARTS CPU %CPU/R %CPU/L MEM %MEM/R %MEM/L IP           NODE                   AGE    ││
│ kube-system  coredns-54996dc9b4-4rf9r                 ●  1/1   Running           1   2      2    n/a  80    115     47 10.42.0.21   lima-rancher-desktop   63d    ││
│ kube-system  helm-install-traefik-crd-fm7tx           ●  0/1   Completed         0   0      0      0   0      0      0 n/a          lima-rancher-desktop   63d    ││
│ kube-system  helm-install-traefik-dfmch               ●  0/1   Completed         2   0      0      0   0      0      0 n/a          lima-rancher-desktop   63d    ││
│ kube-system  local-path-provisioner-77b9867795-h7lhm  ●  1/1   Running           1   1    n/a    n/a  57    n/a    n/a 10.42.0.19   lima-rancher-desktop   63d    ││
│ kube-system  metrics-server-6dc596dfb8-68drn          ●  1/1   Running           1   6      6    n/a  90    129    n/a 10.42.0.22   lima-rancher-desktop   63d    ││
│ kube-system  svclb-traefik-1a9e7a4b-fbgmm             ●  2/2   Running           2   0    n/a    n/a   3    n/a    n/a 10.42.0.18   lima-rancher-desktop   63d    ││
│ kube-system  traefik-59b7647586-56gxw                 ●  1/1   Running           1   1    n/a    n/a 179    n/a    n/a 10.42.0.20   lima-rancher-desktop   63d    ││
│                                                                                                                                                                   ││
│                                                                                                                                                                   ││
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘┘
<pod>
```

- "0" drücken, um alle Pods anzuzeigen, auch die nicht aktiven

- ":q", wie in vi, um k9s zu verlassen

## Command Completion aktivieren (siehe auch [Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/))

- Damit man die Kommandos für `kubectl` mit der Tab-Taste vervollständigen kann (z. B. "kubectl r" + Tab → "kubectl run"), muss man `.bashrc` bearbeiten und folgende Zeilen einfügen.

```bash
[[ -r "/opt/homebrew/etc/profile.d/bash_completion.sh" ]] && . "/opt/homebrew/etc/profile.d/bash_completion.sh"

     ### Kubernetes Completion
     source <(kubectl completion bash)

     ### kubectl completion
     complete -o default -F __start_kubectl k
```
Damit braucht man nur noch einen Teil eines Kommandos einzutippen und kann den Rest mit der Tab-Taste vervollständigen.

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[Nächste Lektion →](01a%20-%20Kubernetes-Grundlagen.md)

## Verwandte Notizen

- [01 - Installation von Helm](../03%20-%20Helm/01%20-%20Installation%20von%20Helm.md)
- [02 - Tastenkommandos](../02%20-%20K9s/02%20-%20Tastenkommandos.md)
