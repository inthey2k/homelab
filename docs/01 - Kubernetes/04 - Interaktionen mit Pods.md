# Lektion 4 Interaktionen mit einem Pod

Erweiterte Auflistung der aktuellen Pods in dem Namespace:

```console
Saschas-MacBook-Pro:homelab sascha$  k get pods -o wide
NAME              READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
apache            1/1     Running   0          23h   10.42.0.36   lima-rancher-desktop   <none>           <none>
nginx-from-docs   1/1     Running   0          11m   10.42.0.40   lima-rancher-desktop   <none>           <none>
nginx-from-yaml   1/1     Running   0          27m   10.42.0.38   lima-rancher-desktop   <none>           <none>
Saschas-MacBook-Pro:homelab sascha$ k delete pod nginx-from-yaml
pod "nginx-from-yaml" deleted from default namespace
```

Kommando IN EINEM Pod ausführen:

Die Option "`-it`" bedeutet quasi "interaktive Shell", dabei ist i=StdIn wird an Container geleitet, und t=StdIn ist ein TTY

```console
Saschas-MacBook-Pro:homelab sascha$ k exec -it nginx-from-docs -- /bin/bash
root@nginx-from-docs:/#
```

Jetzt ist man IM pod

```console
root@nginx-from-docs:/# cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 9 (stretch)"
NAME="Debian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

root@nginx-from-docs:/# cd /etc/nginx
root@nginx-from-docs:/etc/nginx# ls -la
total 48
drwxr-xr-x 3 root root 4096 Mar 27  2019 .
drwxr-xr-x 1 root root 4096 Dec  5 16:26 ..
drwxr-xr-x 2 root root 4096 Mar 27  2019 conf.d
-rw-r--r-- 1 root root 1007 Dec  4  2018 fastcgi_params
-rw-r--r-- 1 root root 2837 Dec  4  2018 koi-utf
-rw-r--r-- 1 root root 2223 Dec  4  2018 koi-win
-rw-r--r-- 1 root root 5170 Dec  4  2018 mime.types
lrwxrwxrwx 1 root root   22 Dec  4  2018 modules -> /usr/lib/nginx/modules
-rw-r--r-- 1 root root  643 Dec  4  2018 nginx.conf
-rw-r--r-- 1 root root  636 Dec  4  2018 scgi_params
-rw-r--r-- 1 root root  664 Dec  4  2018 uwsgi_params
-rw-r--r-- 1 root root 3610 Dec  4  2018 win-utf
root@nginx-from-docs:/etc/nginx#
```

Man sieht: Es ist hier ein voll funktionsfähiges Linux-Betriebssystem. In diesem Fall Debian

Verlassen des Pods mit Ctrl+D, dann ist man zurück auf der Shell des Hosts

Man kann auch von einem Pod aus einen anderen anfunken. Z. B. ein ping vom apache-Pod auf den nginx-Pod:

```console
Saschas-MacBook-Pro:homelab sascha$ k exec -it apache -- /bin/bash
root@apache:/usr/local/apache2# apt upgrade && apt install curl iputils-ping
root@apache:/usr/local/apache2# ping -c2 10.42.0.40
PING 10.42.0.40 (10.42.0.40) 56(84) bytes of data.
64 bytes from 10.42.0.40: icmp_seq=1 ttl=64 time=0.120 ms
64 bytes from 10.42.0.40: icmp_seq=2 ttl=64 time=0.150 ms

--- 10.42.0.40 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1064ms
rtt min/avg/max/mdev = 0.120/0.135/0.150/0.015 ms
root@apache:/usr/local/apache2# curl 10.42.0.40
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
        body {
                width: 35em;
                margin: 0 auto;
                font-family: Tahoma, Verdana, Arial, sans-serif;
        }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
root@apache:/usr/local/apache2#
```

Ctrl+D zum Beenden

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](03%20-%20Pods%20aus%20YAML-Dateien.md) · [Nächste Lektion →](05%20-%20Deployments.md)

## Verwandte Notizen

- [03 - Pods mit K9s](../02%20-%20K9s/03%20-%20Pods%20mit%20K9s.md)
