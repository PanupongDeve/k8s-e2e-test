### Deploy
```bash
helm install postgresql oci://registry-1.docker.io/bitnamicharts/postgresql -f values.yaml --namespace e2e-test \
  --set-string global.postgresql.auth.postgresPassword="1q2w3e4r5t6y"
```