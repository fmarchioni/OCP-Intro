# Demo Podman
----

FROM docker.io/httpd:2.4

# Imposta una variabile d'ambiente
ENV SERVER_ADMIN=admin@example.com

# Aggiorna e installa curl per testare il server
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

COPY ./public-html/ /usr/local/apache2/htdocs/
----
 


public-html/index.html
Hello world!

podman build -t my-apache2 .

podman run --rm --name httpd  -p 8080:80  my-apache2


[student@workstation ~]$ ps -ef --forest | less

[student@workstation ~]$ ls -l /proc/11725/ns
total 0
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 cgroup -> 'cgroup:[4026531835]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 ipc -> 'ipc:[4026531839]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 mnt -> 'mnt:[4026532334]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 net -> 'net:[4026531840]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 pid -> 'pid:[4026531836]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 pid_for_children -> 'pid:[4026531836]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 time -> 'time:[4026531834]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 time_for_children -> 'time:[4026531834]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 user -> 'user:[4026532333]'
lrwxrwxrwx. 1 student student 0 Nov  8 05:41 uts -> 'uts:[4026531838]'
 
[student@workstation ~]$ sudo ls -l /proc/1/ns
total 0
lrwxrwxrwx. 1 root root 0 Nov  8 04:33 cgroup -> 'cgroup:[4026531835]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 ipc -> 'ipc:[4026531839]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 mnt -> 'mnt:[4026531841]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 net -> 'net:[4026531840]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 pid -> 'pid:[4026531836]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 pid_for_children -> 'pid:[4026531836]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 time -> 'time:[4026531834]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 time_for_children -> 'time:[4026531834]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 user -> 'user:[4026531837]'
lrwxrwxrwx. 1 root root 0 Nov  8 05:42 uts -> 'uts:[4026531838]'


# Openshift

oc new-app httpd:2.4~https://github.com/sclorg/httpd-ex
oc get all
watch oc get all
oc expose service httpd-ex
   
curl httpd-ex-test.apps.ocp4.example.com

oc delete all --all

 oc new-app httpd:2.4~https://github.com/fmarchioni/httpd-ex

## Modifica sorgente di https://github.com/fmarchioni/httpd-ex/blob/master/index.html  e rebuild


 oc expose service httpd-ex
 oc get route
 curl httpd-ex-test.apps.ocp4.example.com
