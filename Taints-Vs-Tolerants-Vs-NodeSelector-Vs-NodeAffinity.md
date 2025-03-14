Taints and Tolerants, NodeSelector and NodeAffinity

All these concepts are used for scheduling pods on nodes but a bit confused about which one should be used when and why. To understand this, let's go back in time when we had none of these and the pods could be scheduled on any node that is picked up by the scheduler. 

Let's say we are managing a cluster for two clients, client A and client B, and we want dedicated nodes for those clients. Let us assume we want to dedicate `node01` for cleint A and `node02` for cleint B. How to make sure the pods from client A are not placed on node02 and similarly pods of client B are not placed on node01. 

## Tainta
To solve this issue we came up with `Taint`. When you taint a node, no pods can be scheduled on that node. So what is the use if no pods will be scheduled on that node? Well, we can add something in our pods definition that provides them with the ability to be scheduled on the tainted node. We call this as `toleration`. You make pods tolerant to the taints applied on the nodes so that they could be scheduled on the node they are tolerant to. In our example, we would like to taint node01 with client A and node02 with client B. To acheive this we run following command (ignore the value NoSchedule for now. It is out of scope of this article)
```
kubectl taint nodes node01 client=A:NoSchedule
kubectl taint nodes node02 client=B:NoSchedule
```

## Toleration
Once we apply the taint on the nodes we need to make pods from respective clients tolerant to respective taints. For this, we add tolerations in the pod definition file to make pods from cleint A tolerant to the taint applied on node01. Similarly, make pods from client B tolerant to taint applied on node02.


Example spec for pods from client A. For client B, replace the `value` with `"B"`.
```
...
spec:
	tolerations:
		- key: "client"
		  operator: "Equals"
		  value: "A"
		  effect: "NoSchedule"
...
```

When the pods are scheduled, the scheduler looks for available nodes and tries to schedule on one of the nodes. But since we have applied taint to the nodes, only the pods that are tolerant to the taint are allowed to be scheduled on that node. As a result, pods from client A are scheduled on node01 and pods from client B are scheduled on node02

With this we achieved the purpose of scheduling pods on respective nodes but what if there is one more node - `node03`. In this case, the scheduler can schedule pods from any client onto this third node `node03` despite the fact that we made the pods tolerant. **This is because taints only make sure that no other pods can be scheduled on the node but it does not restrict pods from being scheduled on other nodes.**
Practically you can apply taint on node03 as well so that no other pods will be scheduled on node03 but if you have hundreds of nodes then applying taints to each node is not a great idea. 


<img width="927" alt="image" src="https://github.com/manojjawalkar/k8s-notes/assets/13977043/ba21b166-1278-4245-8ecf-78c9171aee0e">

## Node Selector
This is where the **Node Selector** comes into the picture. With node selector, we add a label in the pod definition file of the node that we want our pod to be scheduled on. For this, we first need to label the nodes. Labelling the nodes is similar to tainting. The below command will label the node01 with `key=client` and `value=A`
```
kubectl label nodes node01 client=A
```
After labelling the node, we add that label in the pod definition file under spec section. This will make sure that the pod will always be scheduled on the node with the matching label.
```
...
spec: 
	nodeSelector:
		client: A
...
```
 

But the problem here is if we have pods which does not have any node selector set, those pods can be placed on the nodes with any label. So we can have pods from any other client running on node01.


<img width="1165" alt="image" src="https://github.com/manojjawalkar/k8s-notes/assets/13977043/499c8e22-a7a8-41f5-8cf0-040aa188715e">



As you can see in the above image a red pod is placed on the node that is labelled to accept app=blue. This is because a node can have multiple labels. To overcome this we have to make use of combination of the taints, tolerations, and node selector. To achieve our desired state we first taint the ndoes with respective clients so that no other pod can be scheduled on those nodes. Next, we add node selector so that the pods are only scheduled on the desired nodes. So with node selector we made sure our pods are always scheduled on the nodes we want and to avoid other pods to be scheduled on the nodes we use taints.

## Node Affinity
With node selector we can only use simple logic like app=frontend or size=small. What if we want to use complex logic like size = small or medium OR app= blue or green or yellow. For this we have node affinity. To achieve this we add affinity under the spec of the pod

Node affinity for size = small or medium. With the below spec the pod will be placed on any node that has label set to small or medium.
```
...
spec:
	affinity:
		nodeAffinity:
			requiredDuringSchedulingIgnoredDuringExecution:
				nodeSelectorTerms:
					- matchExpressions:
						- key: size
						  operator: Equals
						  values:
							- small
							  medium
...
```


Node affinity for color = blue or yellow or orange
```
...
spec:
		affinity:
			nodeAffinity:
				requiredDuringSchedulingIgnoredDuringExecution:
					nodeSelectorTerms:
						- matchExpressions:
							- key: color
							  operator: Equals
							  values:
								- blue
								  yellow
								  orange
...
```

## Removing taint
To remove taints from the node you use the same command you used to taint and append "-" minus sign at the end
`controlplane ~ ➜  k taint node node01 client=A:NoSchedule`
`node/node01 tainted`

`controlplane ~ ➜  k taint node node01 client=A:NoSchedule-`
`node/node01 untainted`


## The NoExecute effect 
If the node is already tainted and you're trying to run a pod on it with tolerations applied, but the effect is "NoExecute", then:

The pod will NOT be scheduled on the node.

The "NoExecute" effect takes precedence over the toleration, and the pod will not be allowed to run on the tainted node.

In this case, the toleration is essentially ignored, and the pod will be treated as if it doesn't have a toleration for the taint.

To schedule the pod on the tainted node, you would need to:

1. Remove the taint from the node (if possible).
2. Update the toleration to have an effect of "PreferNoSchedule" or "NoSchedule" (instead of "NoExecute").
3. Create a new pod with the updated toleration.