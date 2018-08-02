## Wildcard Gateway conflict

The [helloworld sample](https://github.com/apigee/istio-mixer-adapter/blob/master/samples/istio/helloworld.yaml) declares a Gateway that uses a wildcard "*" hosts value. However, there can only be one such Gateway definition. So if you've previously deployed anything else that includes a wildcard Gateway, client calls to helloworld will fail with a 404 status.

For example, if you deployed the Istio [Bookinfo example](https://istio.io/docs/examples/bookinfo) and it's Gateway to your mesh, you'd see two Gateways in Istio that have a wildcard hosts value:

    $ istioctl get gateways
    GATEWAY NAME         HOSTS     NAMESPACE   AGE
    bookinfo-gateway     *         default     20s
    helloworld-gateway   *         default     3s

A simple resolution to the problem could be to simply delete the other gateway:

    kubectl delete gateway bookinfo-gateway
