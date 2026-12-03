# inotify

Raises the node inotify limits (`fs.inotify.max_user_instances` and `fs.inotify.max_user_watches`) to fix `too many open files` errors from fsnotify watchers.

The chart runs a privileged DaemonSet on every node that applies the sysctl values on the host and persists them to `/etc/sysctl.d/99-inotify.conf`.

## Install

```bash
helm repo add tankgauravgt https://charts.tankgauravgt.me
helm repo update
helm install inotify tankgauravgt/inotify --namespace kube-system
```

## Values

| Key | Default | Description |
| --- | --- | --- |
| `name` | `tune-inotify` | DaemonSet name |
| `image.repository` | `busybox` | Image repository |
| `image.tag` | `1.36` | Image tag |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `hostPID` | `true` | Run with the host PID namespace (required for `nsenter`) |
| `securityContext.privileged` | `true` | Run privileged (required for `nsenter`) |
| `sysctl.maxUserInstances` | `8192` | `fs.inotify.max_user_instances` |
| `sysctl.maxUserWatches` | `524288` | `fs.inotify.max_user_watches` |