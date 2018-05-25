### build

    bin/local_install.sh

### create your mixs config

Be sure to set the appropriate values in the source files first. 
If you change the source values, remember to rerun this `cat` command.

    ADAPTER_DIR=$GOPATH/src/github.com/apigee/istio-mixer-adapter
    MIXER_DIR=$GOPATH/src/istio.io/istio/mixer

    cat $ADAPTER_DIR/install/apigee-definitions.yaml \
      $ADAPTER_DIR/install/apigee-handler.yaml \
      $ADAPTER_DIR/install/apigee-rule.yaml \
      > $MIXER_DIR/testdata/config/apigee.yaml

### run mixer server

    MIXER_CMD_DIR=$GOPATH/out/linux_amd64/release

    $MIXER_CMD_DIR/mixs server --alsologtostderr --configStoreURL=fs://$MIXER_DIR/testdata/config --log_output_level default:error,attributes:info,adapters:debug

note: on Mac OS, use `MIXER_CMD_DIR=$GOPATH/out/darwin_amd64/release`

### mixer check examples

    API_KEY=<your api key>
    $MIXER_CMD_DIR/mixc check \
    --string_attributes="destination.service=helloworld.default.svc.cluster.local,request.path="/"" \
    --stringmap_attributes="request.headers=x-api-key:$API_KEY,destination.labels=istio:test"

    $MIXER_CMD_DIR/mixc check --string_attributes="destination.service=helloworld.default.svc.cluster.local,request.path="/",request.api_key=$API_KEY"

### mixer report examples

    API_KEY=<your api key>
    $MIXER_CMD_DIR/mixc report \
    --string_attributes='destination.service=helloworld.default.svc.cluster.local,request.path="/",request.method="GET",request.useragent="mixc"' \
    --stringmap_attributes="request.headers=x-api-key:$API_KEY" \
    --timestamp_attributes="request.time=2018-05-01T01:00:00Z,response.time=2018-05-01T01:01:00Z"
