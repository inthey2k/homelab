# Kube API Server
Here, we will talk about the kube-apiserver in Kubernetes. 

Earlier, we discussed that the kube-apiserver is the primary management component in Kubernetes. 

When you run a `kubectl` command, the `kubectl` utility is, in fact, reaching out to the kube-apiserver. 

The kube-apiserver first authenticates the request and validates it. It then retrieves the data from the etcd cluster and responds back with the requested information. 

You don't really need to use the `kubectl` command line. Instead, you could also invoke the APIs directly by sending a POST request like this:

```bash
$ curl -X POST /api/v1/namespaces/default/pods ...[other]
```

Let's look at an example of creating a pod. 

When you do that, as before, the request is authenticated first and then validated. 
In this case, the API server 
- creates a pod object without assigning it to a node, 
- updates the information in the etcd server, 
- and updates the user that the pod has been created. 
The scheduler continuously monitors the API server and realizes that there is a new pod with no node assigned. 
The scheduler identifies the right node to place the new pod on and communicates that back to the kube API server. 
The API server then updates the information in the etcd cluster. 
The API server then passes that information to the kubelet in the appropriate worker node. 
The kubelet then creates the pod on the node and instructs the container runtime engine to deploy the application image. Once done, the kubelet updates the status back to the API server, and the API server then updates the data back in the etcd cluster. 

A similar pattern is followed every time a change is requested. 

The kube API server is at the center of all the different tasks that need to be performed to make a change in the cluster. 

## Summary
The kube-apiserver is responsible for authenticating and validating requests, retrieving and updating data in the etcd data store. 

In fact, kube-apiserver is **the only** component that interacts directly with the etcd data store. 

The other components, such as the scheduler, kube-controller manager, and kubelet, use the API server to perform updates in the cluster in their respective areas. 

If you bootstrapped your cluster using the kubeadm tool, then you don't need to know this, but if you are setting up the hard way, then the kube-apiserver is available as a binary in the Kubernetes release page. Download it and configure it to run as a service on your Kubernetes master node. 

The kube-apiserver is run with a lot of parameters, as you can see here.
<img src="../../images/06%20-%20CKA%20Course%20Notes/00-Core-Concepts/07-Kube-API-Server/file-20261221140456129.png" style="width: 40vw;">
### Besonderheit in Rancher Desktop
Die im Bild gezeigte Datei ist typisch für Kubernetes-Installationen, bei denen kube-apiserver als statischer Pod über systemd bzw. kubelet verwaltet wird. Auf meinem Mac habe ich aber wegen Rancher Desktop, der nur einen einzigen Cluster betreiben kann, einen zweiten Cluster als Docker-Container mit `k3d` installiert. Da kann man im Container nachsehen, ob man fündig wird.
```bash
Saschas-MacBook-Pro:homelab sascha$ docker ps | grep -Ei 'k3d-cka-server'
afcb0344eb3d   ghcr.io/k3d-io/k3d-proxy:5.9.0   "/bin/sh -c nginx-pr…"   5 days ago       Up 48 minutes   80/tcp, 0.0.0.0:54963->6443/tcp   k3d-cka-serverlb
8d6a07cd9ee9   rancher/k3s:v1.36.4-k3s1         "/bin/k3d-entrypoint…"   5 days ago       Up 48 minutes                                     k3d-cka-server-0
Saschas-MacBook-Pro:homelab sascha$ docker exec -it k3d-cka-server-0 sh
~ # ps aux | grep -E '[k]3s|[k]ube-apiserver'
   39 root     /bin/k3s server
  487 root     /bin/containerd-shim-runc-v2 -namespace k8s.io -id 8fa7ea25e8977bb1fb19d9ce2deba8842cd2b4b6455a4f5d895ed4ecf49a719f -address /run/k3s/containerd/containerd.sock
  863 root     /bin/containerd-shim-runc-v2 -namespace k8s.io -id 21f255919b2b751f2cdf81dc53bb572c633ba61b0b9eed55185a75a9d60fad24 -address /run/k3s/containerd/containerd.sock
  882 root     /bin/containerd-shim-runc-v2 -namespace k8s.io -id 49a98033e3950eb5cdb9c30a54993dddf9731cab5fec8740e9b65a0e061d0878 -address /run/k3s/containerd/containerd.sock
  892 root     /bin/containerd-shim-runc-v2 -namespace k8s.io -id 4a5450732954aacadee27465efada380da702a7292c5bbdf2c2d8b55761e0cd9 -address /run/k3s/containerd/containerd.sock
  934 root     /bin/containerd-shim-runc-v2 -namespace k8s.io -id cb0c58aeb699fd9697db26f95aebe18962581bc4f96531066cdedead5b59dc4d -address /run/k3s/containerd/containerd.sock
~ # ls -l /etc/systemd/system/
ls: cannot access '/etc/systemd/system/': No such file or directory
~ # tr '\0' ' ' < /proc/39/cmdline

/bin/k3s server
```
Man sieht hier leider keine Aufrufparameter, mit denen Der Prozess gestartet worden ist.

Throughout this section, we're going to take a peek at how to install and configure these individual components of the Kubernetes architecture. You don't have to understand all of the options right now, but I think having a high-level understanding of some of these now will make it easier later (when we configure the whole cluster and all of its components from scratch). The Kubernetes architecture consists of a lot of different components working with each other, talking to each other in many different ways, so they all need to know where the other components are. There are different modes of authentication, authorization, encryption, and security, and that's why you have so many options. When we go through the relevant section in the course, we will pull up this file and look at the relevant options. For now, we will look at a few important ones. A lot of them are certificates that are used to secure the connectivity between different components. We look at these certificates in more detail when we go through the SSL/TLS certificates lecture later in this course. There is a whole section just for it, so we will get rid of them for now. Just remember, all of the various components we are going to look at in this section will have certificates associated with them. The option `etcd servers` is where you specify the location of the etcd servers. This is how the kube-apiserver connects to the etcd servers. How do you view the kube-apiserver options in an existing cluster? It depends on how you set up your cluster:

- If you set it up with the kubectl tool, the kube admin deploys the kube API server as a pod in the kube system namespace on the master node. You can see the options within the pod definition file located at the /etc/kubernetes/manifests folder.
- In a non-kube admin setup, you can inspect the options by viewing the kube API server service located at /etc/systemd/system/kubeapi server.service. You can also see the running process and the effective options by listing the process on the master node and searching for kube-apiserver.

Well, that's it for this lecture.