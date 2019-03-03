Update a cluster (mizuna in this case)

```
export NAME=mizuna.io
export KOPS_STATE_STORE=s3://mizuna-io-state-store
```

## Validate the cluster:

`kops validate cluster`

```
Validating cluster mizuna.io

INSTANCE GROUPS
NAME			ROLE	MACHINETYPE	MIN	MAX	SUBNETS
master-us-west-2a	Master	m3.medium	1	1	us-west-2a
nodes			Node	t2.medium	2	2	us-west-2a

NODE STATUS
NAME						ROLE	READY
ip-172-20-32-246.us-west-2.compute.internal	master	True
ip-172-20-47-186.us-west-2.compute.internal	node	True
ip-172-20-55-231.us-west-2.compute.internal	node	True

Your cluster mizuna.io is ready

```

## edit the cluster
`kops edit ig master-us-west-2a`

`kops update cluster mizuna.io`

`kops update cluster mizuna.io --yes`

`kops rolling-update cluster`

`kops rolling-update cluster --yes`



