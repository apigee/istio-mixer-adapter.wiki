### Do you see "started product manager" in the mixer logs?

```
$ kubectl -n istio-system logs $(kubectl -n istio-system get po -l istio-mixer-type=policy -o 'jsonpath={.items[0].metadata.name}') mixer | grep "started product manager"

2019-04-12T23:30:17.228291Z	info	adapters	started product manager	{"adapter": "theganyo1-eval~test"}
```

If you're certain you've applied everything correctly but you don't see this line, you may have run into a known issue with the Istio 1.0.2 Mixer. Try restarting the Istio Mixer pods to ensure they pick up the configuration:

```
$ kubectl -n istio-system delete po $(kubectl -n istio-system get po -l istio-mixer-type=policy -o 'jsonpath={.items[0].metadata.name}')
$ kubectl -n istio-system delete po $(kubectl -n istio-system get po -l istio-mixer-type=telemetry -o 'jsonpath={.items[0].metadata.name}')
```
