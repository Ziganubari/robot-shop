# Incident Drill Report: `redis-0` Stuck in Pending

- **Namespace:** `robot-shop`
- **Affected Resource:** `statefulset/redis`, `pod/redis-0`, `pvc/data-redis-0`
- **Alert Rule:** `RobotShopPodFailed` (routed to Slack `#alerts` via `slack-robot-shop`)

## Summary & Root Cause
`redis-0` remained `0/1 Pending` due to `ProvisioningFailed` on `data-redis-0`: `storageclass.storage.k8s.io "standard" not found`. The AKS cluster does not define a `standard` StorageClass; its default class is `default` (`disk.csi.azure.com`).

## Resolution
1. Verified available classes with `kubectl get storageclass` (`default` was the cluster default).
2. Exported `redis` StatefulSet to `redis-sts.yaml` and updated `storageClassName` from `standard` to `default`.
3. Deleted the orphaned StatefulSet (`--cascade=orphan`) and stuck `data-redis-0` PVC, re-applied `redis-sts.yaml`, and recreated `redis-0`.
4. Verified `redis-0` reached `1/1 Running` (`88s`) and `data-redis-0` is `Bound` (`1Gi`).

## Follow-Up / Prevention
- Parameterize `storageClassName` in the `robot-shop` manifests/Helm values for AKS (`default` or `managed-csi`) instead of hardcoding `standard`.
- Exclude temporary exported YAML files like `redis-sts.yaml` from Git.
