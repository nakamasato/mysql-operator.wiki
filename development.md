# Kubernetes Operator
## [Operator SDK](https://github.com/operator-framework/operator-sdk)

Version: [v1.15.0](https://github.com/operator-framework/operator-sdk/releases/tag/v1.15.0)

Used commands:

1. Initialize the project.

    ```
    operator-sdk init --domain nakamasato.com --repo github.com/nakamasato/mysql-operator
    ```
1. Create API resources and their controllers.
    ```
    operator-sdk create api --group mysql --version v1alpha1 --kind MySQL --resource --controller
    operator-sdk create api --group mysql --version v1alpha1 --kind MySQLUser --resource --controller
    ```
1. Create admission webhook.
    1. `--defaulting` (not used)
    1. `--conversion`
        ```
        operator-sdk create webhook --group mysql --version v1alpha1 --kind MySQL --conversion --programmatic-validation
        ```

## Finalizers
- https://book.kubebuilder.io/reference/using-finalizers.html
- https://zdyxry.github.io/2019/09/13/Kubernetes-%E5%AE%9E%E6%88%98-Operator-Finalizers/
- https://sdk.operatorframework.io/docs/building-operators/golang/advanced-topics/
## Webhook
- https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/
- https://docs.giantswarm.io/advanced/custom-admission-controller/
- https://sdk.operatorframework.io/docs/building-operators/golang/webhook
- https://zoetrope.github.io/kubebuilder-training/controller-runtime/webhook.html

## Testing
- [KUbernetes Testing TooL (kuttl)](https://kuttl.dev/)
- [Ginkgo (A Golang BDD Testing Framework)](https://onsi.github.io/ginkgo/)
- [Gomega (Ginkgo's preferred matcher library)](https://onsi.github.io/gomega/)

# MySQL
- https://github.com/go-sql-driver/mysql/wiki/Examples
