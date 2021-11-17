# test - scorecard

Statically validate your operator bundle.

## Basics

```
operator-sdk scorecard ./bundle --wait-time 60s
```

Default tests:
- basic-check-spec-test
- olm-bundle-validation-test
- olm-crds-have-validation-test
- olm-crds-have-resources-test
- olm-spec-descriptors-test
- olm-status-descriptors-test

More:
- [custom test example](https://github.com/operator-framework/operator-sdk/blob/09c3aa14625965af9f22f513cd5c891471dbded2/images/custom-scorecard-tests/main.go)
- [Writing Custom Scorecard Tests](https://sdk.operatorframework.io/docs/testing-operators/scorecard/custom-tests/)
- [Validating Operators using the scorecard tool](https://docs.openshift.com/container-platform/4.9/operators/operator_sdk/osdk-scorecard.html)

## kuttl in scorecard (WIP)

You can run kuttl in scorecard but currently just create MySQL Deployment and Service.

```
operator-sdk scorecard ./bundle --selector=suite=kuttlsuite --wait-time 60s
```

Internally, it runs as follows:

1. run kuttl in [entrypoint](https://github.com/operator-framework/operator-sdk/blob/master/images/scorecard-test-kuttl/entrypoint)
    ```shell
    kubectl-kuttl test ${KUTTL_PATH} \
        --config=${KUTTL_CONFIG} \
        --namespace=${SCORECARD_NAMESPACE} \
        --report=JSON --artifacts-dir=/tmp > /tmp/kuttl.stdout 2> /tmp/kuttl.stderr
    ```
1. [main.go](https://github.com/operator-framework/operator-sdk/blob/master/images/scorecard-test-kuttl/main.go) converts the kuttl result into scorecard result (`v1alpha3.TestStatus`)

    ```shell
    [21-09-20 23:52:01] [docker-desktop] masato-naka at mac in ~/repos/nakamasato/operator-sdk/images/scorecard-test-kuttl on update-writing-kuttl-scorecard-tests ✔
    ± go run ./main.go
    {
        "results": [
            {
                "name": "with-valid-mysql",
                "state": "pass"
            }
        ]
    }
    ```

Reference:

- [Writing Kuttl Scorecard Tests](https://sdk.operatorframework.io/docs/testing-operators/scorecard/kuttl-tests/)
