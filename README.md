# Manual things needed

## Setup
The k8up restic password has to be manually deployed in a secret called `{{ .Release.Name }}-backup` with the key `password`.

The unseal secret can be deployed manually (or via .Values.env.SEAL_SECRET via CI as APPFLOW_SEAL_SECRET secret or pipeline variable) and must anyway be configured in the `values-$env.yaml` because extraSecretEnvironmentVars is not templated:
```
    extraSecretEnvironmentVars:
      - envName: SEAL_SECRET
        # needs to have the same prefix as the release
        secretName: "dev-seal"
        secretKey: SEAL_SECRET
```

### Init the pod
bao has to be initially setup to create its own keys:
```
bao operator init
```
Copy and backup the output.

## Enable kubernetes authentication
In the container, log in with the earlier generated token:
```
bao login
```
Enable kubernetes authentication:
```
bao auth enable kubernetes
bao write auth/kubernetes/config kubernetes_host=https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT
```

The service account additionally needs the auth:delegator clusterrole:
```
kubectl --as system:admin create clusterrolebinding "$NAMESPACE-auth-delegator" --clusterrole=system:auth-delegator --serviceaccount=$NAMESPACE:$RELEASE_NAME-openbao
```

## Configuration for backup:
The template will automatically create and use a SA called {{ .Release.Name }}-backup.
That account is used for the OpenBao Raft Snapshot endpoint to create a snapshot

These are the permissions/policies/roles that are setup by hand:

policy:
```
$ bao policy write backup - <<'EOF'
> path "sys/storage/raft/snapshot" {
>   capabilities = ["sudo", "read"]
> }
> EOF
```

role:
```
bao write auth/kubernetes/role/backup \
  bound_service_account_names="{{ .Release.Name }}-backup" \
  bound_service_account_namespaces="{{ .Release.Namespace }}" \
  token_policies="backup" \
  token_ttl="1h" \
  token_max_ttl="4h"
```
