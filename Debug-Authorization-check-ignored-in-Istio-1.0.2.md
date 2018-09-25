First, check the Mixer logs:

```
ki logs $(ki get po -l istio-mixer-type=policy -o 'jsonpath={.items[0].metadata.name}') mixer
```

The Mixer logs must contain a line with `started product manager` or Mixer has not correctly initialized the adapter. If you're certain you've applied everything correctly but you don't see this line, you may have run into a known issue with the Istio 1.0.2 Mixer. Try restarting the Istio Mixer pods to ensure they pick up the configuration:

```
ki delete po $(ki get po -l istio-mixer-type=policy -o 'jsonpath={.items[0].metadata.name}')
ki delete po $(ki get po -l istio-mixer-type=telemetry -o 'jsonpath={.items[0].metadata.name}')
```
