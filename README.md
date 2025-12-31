 ----create the PersistentVolume object and check on its status:

 kubectl create -f logs-pv.yaml
 kubectl get pv

 ----create the file logs-pvc.yaml to define the PersistentVolumeClaim
 kubectl create -f logs-pvc.yaml
 kubectl get pvc
 
----create the file nginx-pod.yaml to define the pod and bind the PersistentVolumeClaim logs-pvc to it.
kubectl create -f nginx-pod.yaml
kubectl get pods



