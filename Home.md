# Microsoft_sql_by_Azure_data_studio

|Tools|Version|Discliption|
|-----|-------|-----------|
|Azure Data Studio|[1.45.1 ขึ้นไป](https://learn.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio?view=sql-server-ver16&tabs=redhat-install%2Credhat-uninstall)|ใช้เพื่อเขียนคำสั่งเพื่อรัน MSSQL|
|Docker Desktop|[4.22.0 ขึ้นไป](https://www.docker.com/products/docker-desktop/)|ใช้เพื่อสร้าง Environment ให้กับ ดาต้าเบส|

---

## วิธีการใช้งานเบื้องต้น

Pull docker image and container

1. pull image โดยเราจะใช้เป็น Azure sql edge

```rust
docker pull mcr.microsoft.com/azure-sql-edge
```

2. docker run เพื่อใช้งาน image

MAC

```rust
docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=yourStrong(!)Password' -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge
```
WINDOW หากใช้ power shell
```rust
docker run --cap-add SYS_PTRACE -e "ACCEPT_EULA=1" -e "MSSQL_SA_PASSWORD=yourStrong(!)Password" -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge
```

โดยรหัสผ่านต้องตั้งให้ผ่านเหณฑ์ ไม่งั้นจะไม่สามารถรันได้

3.เปิดดาต้าเบสบน Azure Data Studio

![image](https://github.com/FoolsPoo/Azure_sql_server_WORKSHOP/assets/64836722/7edc744e-b360-462d-b177-b9a0881c5ff7)

Login เพื่อเข้าใช้งาน


![image](https://github.com/FoolsPoo/Azure_sql_server_WORKSHOP/assets/64836722/ce0f1839-6c0a-4e55-807a-0fc813b09cee)
