### 底层容器技术
* Docker
* Rocket
### 起源
* Borg
## 概念
### Service
* 唯一指定名字
* 虚拟IP和Port
* 能提供某种远程服务能力
* 被映射到提供这种服务能力的一组容器应用上
* Service的服务进程都基于Socket对外提供服务
* Service中有一个或多个服务进程
### Pod
* 一个服务进程包装成一个Pod
* Pod具有指定Label
* Pod通过Service的Label Selector于Service关联
* 运行在Node上
* Pod中运行一个特殊的容器Pause
### Pause
* 运行在Pod中的特殊容器
* 业务容器共享Pause的网络栈和Volume挂载卷
### Node
* 物理机或云中的虚拟机
* 一个Node通常运行几百个Pod
## 集群管理
### Master节点
* kube-apiserver
* kube-controller-manager
* kube-scheduler
### Node工作节点
* kubelet
* kube-proxy











