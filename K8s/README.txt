kubernetes 
-----------


Architecture
--------------

                    +-------------------------+
                    |       DEVELOPER         |
                    |       kubectl           |
                    +------------+------------+
                                 |
                                 v
                    +-------------------------+
                    |      CONTROL PLANE      |
                    |                         |
                    |  +-------------------+  |
                    |  |    API SERVER     |  |
                    |  +-------------------+  |
                    |           |             |
                    |  +--------+----------+  |
                    |  |                   |  |
                    |  v                   v  |
                    | +-------------+ +--------+
                    | |  SCHEDULER  | | etcd   |
                    | +-------------+ +--------+
                    |                   |
                    |  +-------------------+  |
                    |  | CONTROLLER MANAGER |  |
                    |  +-------------------+  |
                    +------------+------------+
                                 |
                    Assigns Pods to Worker Nodes
                                 |
              +------------------+------------------+
              |                  |                  |
              v                  v                  v
    +------------------+ +------------------+ +------------------+
    |   WORKER NODE 1  | |   WORKER NODE 2  | |   WORKER NODE 3  |
    |                  | |                  | |                  |
    | +--------------+ | | +--------------+ | | +--------------+ |
    | |   KUBELET    | | | |   KUBELET    | | | |   KUBELET    | |
    | +--------------+ | | +--------------+ | | +--------------+ |
    |                  | |                  | |                  |
    | +--------------+ | | +--------------+ | | +--------------+ |
    | |  KUBE-PROXY  | | | |  KUBE-PROXY  | | | |  KUBE-PROXY  | |
    | +--------------+ | | +--------------+ | | +--------------+ |
    |                  | |                  | |                  |
    | +--------------+ | | +--------------+ | | +--------------+ |
    | |     POD 1    | | | |     POD 3    | | | |     POD 5    | |
    | |   Container  | | | |   Container  | | | |   Container  | |
    | +--------------+ | | +--------------+ | | +--------------+ |
    |                  | |                  | |                  |
    | +--------------+ | | +--------------+ | | +--------------+ |
    | |     POD 2    | | | |     POD 4    | | | |     POD 6    | |
    | |   Container  | | | |   Container  | | | |   Container  | |
    | +--------------+ | | +--------------+ | | +--------------+ |
    +------------------+ +------------------+ +------------------+
              |                  |                  |
              +------------------+------------------+
                                 |
                                 v
                    +-------------------------+
                    |     KUBERNETES SERVICE  |
                    |   Internal Networking  |
                    +------------+------------+
                                 |
                                 v
                    +-------------------------+
                    |       END USERS         |
                    |   Application Access    |
                    +-------------------------+

                +___________________________________________________________________________+

Breakdown  Architecture    
________________________

KUBERNETES CLUSTER
|
+-- CONTROL PLANE
|   |
|   +-- API Server
|   +-- Scheduler
|   +-- Controller Manager
|   +-- etcd
|
+-- WORKER NODES
    |
    +-- Worker Node 1
    |   +-- Kubelet
    |   +-- Kube-proxy
    |   +-- Container Runtime
    |   +-- Pods
    |
    +-- Worker Node 2
    |   +-- Kubelet
    |   +-- Kube-proxy
    |   +-- Container Runtime
    |   +-- Pods
    |
    +-- Worker Node 3
        +-- Kubelet
        +-- Kube-proxy
        +-- Container Runtime
        +-- Pods



---------------------------------------------------------------------------------------------------------
                    

Kube- prefix is reserved for Kubernetes 

Namespace for the default
-------------------------

Default -> Is a namespace; every given pod that is not given or specified will land here 
Kube-node-lease -> Kubelet heartbeats will be sent to this  

Kube-system -> Contains the pods which are required for the Kubernetes system 
kube-public -> It is publicly accessible across the cluster; it's optional 



------------------------------------------------------------------------------------------------------------

Create your own namespace 
-------------------------

kubectl create namespace <namespace_name>

kubeclt appy -f <file_name.yaml>


Yaml file 
---------




-------------------------------------------------------------------------------------------------------------
Imperative  -> Kubectl commands 
Declarative -> YAML file 


-------------------------------


----
Pod 
----
Pod is a functional or Automic unit that runs one or more containers 

We can run multiple containers in a pod 



apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80

















