# Runbook: Robot Shop pod not running

Alerts: RobotShopPodFailed (Slack #alerts). 
Severity: critical

## 1. Confirm
kubectl get pods -n robot-shop
Look for Pending, Failed or CrashLoopBackOff.

## 2. Find the reason 
kubectl describe pod 
POD-NAME -n robot-shop
kubectl get pvc -n robot shop
Known causes: PVC
data redis-0 ask for StorageClass standard, which does not exist on AKS.

## 4. Check
kubectl get pods -n 
robot-shop (redis-0 should be 1/1 Running)
kubectl get pvc -n robot shop (data redis-0 should be Bound)

## 5. After
Write a short blameless note: what happened, what fixed it, what we change.
