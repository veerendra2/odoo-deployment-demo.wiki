## Improvements 
- Combine Vagrantfiles in one and call with `vagrant up <define_name>`
- Nginx open source doesn't have proper `session persistance`
- Test scripts and health checks with K8s

## Notes
### App Storage
- Saving sessions: We can use `PV` with type as `NFS` or cloud provider's storage class with provisionar's like  `AWSElasticBlockStore`, `AzureFile` ,etc.
- Can use `Redis Session Store` to store session instead of file systems
### Monitoring
- Instrument `Odoo` app to get metric(Prometheus).
- `Odoo Cloud Addons` for monitoring 
- Create dedicated VM for prometheus server and configure service discovery for `k8s` with kube-api ip.(may be create service account with `RBAC` of readonly permissions)
### Load Balancing/Proxy
- K8s service already does load balance the traffic with `iptable`
- Proxy `sticky cookie` wont work in opensource Nginx version. For some extent, we can use `ip_hash`, it wont work if the clients behind the proxies/NAT
- Can setup true load balancing with headless service, do service discovery with `consule`, etc
## Vagrantfile
- Tried to use `KVM`, getting issues with Vagrant, not able to start.
- Spend time create interface and attach the Vagrant VMs with specific subnet. But there is problem with minikube which doesn't support to specify `IP`. So I had to specify static IP with default interface for Vagrant VMs, launch minikube with default and get the ip with `minikube ip`
## Postgresql
- `odoo` DB user should able to create create DB, tables, access. Create root permission to `odoo` server and then moved to create db DB roles which is easy to manage
- master/slave simple replication

  

