# Test Cases for Calendar page

## Verify environmental variable

```bash
echo "[TASK 1] Verify POSTGRES DB HOSTNAME"
echo $postgres_host
echo "[TASK 2] Verify POSTGRES DB NAME"
echo $postgres_db
echo "[TASK 3] Verify POSTGRES DB PORT"
echo $postgres_port
echo "[TASK 4] Verify POSTGRES DB USER"
echo $postgres_user
echo "[TASK 5] Verify POSTGRES DB PASSWORD"
echo $postgres_password
echo "[TASK 6] Verify MONGODB CONNECTION STRING"
echo $MONGODB_CLOUD
```

```shell
chmod 755 verifyenv_local.sh && ./verifyenv_local.sh
```