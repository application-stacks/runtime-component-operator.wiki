# Install Runtime Component Operator Development Driver (for testing and demo purposes only)

**Note: This driver is for internal testing and demo purposes only. For production use, refer to the [instructions here](https://github.com/application-stacks/runtime-component-operator/blob/main/doc/user-guide.adoc#operator-installation).**


1. Update your OpenShift cluster with a global pull secret for the cp.stg.icr.io entitled registry:
 - Get an entitlement key to the IBM Entitled Container Fulfillment Registry. Log in to [MyIBM Container Software Library](https://wwwpoc.ibm.com/myibm/products-services/containerlibrary) with the IBMid and password that are associated with the entitled software. Click on 'View library' on the left and it should show that you have entitlement for 'all' IBM software. Follow the process under [Obtaining a staging entitlement key](https://github.ibm.com/alchemy-registry/image-iam/blob/master/obtaining_entitlement.md#obtaining-a-staging-entitlement-key) if you are not able to access the library or you don't have entitlement to 'all' IBM software.
 - In the Entitlement keys section, select `Copy key` to copy the entitlement key to the clipboard.
 - Use the console to configure the global pull secret with entitled registry (cp.stg.icr.io) credentials.
 - In the console, click `Workloads` > `Secrets` and select the `openshift-config` namespace.
 - Find the existing `pull-secret` secret.
 - Select `Edit Secret`.
 - Click `Add Credentials` to add an entry for the entitled registry. Specify `cp.stg.icr.io` as the registry server address, `cp` as the username, and the entitlement key that you obtained in the previous step as the password.


<!--2. Install the Operator using Operator Lifecycle Manager (OLM).

2.1. Create `ImageContentSourcePolicy` for mirroring (this is needed because Operator artifacts are built with production registry reference, but until we GA the images would only be in the staging registry):
 ```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
    name: mirror-config
spec:
    repositoryDigestMirrors:
    - mirrors:
      - cp.stg.icr.io/cp
      source: cp.icr.io/cp
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/cpopen
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/appcafe
 ```
(To apply the resources, create a file and then copy and paste the contents above on your oc enabled system and run oc apply -f \<fileName>\)

2.2. Add the CatalogSource for Runtime Component Operator:
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: rco-v1-catalog
  namespace: openshift-marketplace
spec:
  displayName: RCO 1.6.0-rc.2
  image: 'icr.io/appcafe/runtime-component-operator-catalog@sha256:27a79fc701e17f7531c4b9ef272dd190ebdfe4f54d00c9cd1aad5044534c1511
  sourceType: grpc
```
 
2.3. Install the Runtime Component Operator via OperatorHub in OpenShift UI:

2.3.1. To Install the Runtime Component Operator:
- From the OpenShift UI, click on `Operators` and then `OperatorHub`
- In the search box type `runtime component`. Sometimes it takes a few minutes for the CatalogSource to be loaded by OCP. The operator won't show up until the CatalogSource is loaded. 
- Select the Runtime Component operator **from the above catalog (not `Certified`) and click Install
- Complete the install with the default options

2.3.2. To Upgrade the Runtime Component Operator:
- Uninstall the RCO Operator
- Go to Administration > CustomResourceDefinitions
- Find `CatalogSource`
- Click on Instances and find `rco-v1-catalog`
- Either update image SHA value from wiki or just delete `rco-v1-catalog` instance and recreate from the wiki page with the latest sha value
- Complete the install with the default options

3. Alternative install options (image mirroring is not needed for these):-->


**Note: CatalogSource based install option is not available yet for 1.6.2 release candidate due to the wider infrastructure related issue. When it's available, we'll add the details here and notify.**

2. Install options:
- To install the Operator using kubectl, use the artifacts in https://github.com/application-stacks/runtime-component-operator/tree/deploy-1.6.2/internal/deploy/kubectl
- To install the Operator using kustomize, use the artifacts in https://github.com/application-stacks/runtime-component-operator/tree/deploy-1.6.2/internal/deploy/kustomize/daily

3. Create custom resources (CRs) to deploy applications and to gather trace/dump:
- Follow the [documentation](https://github.com/application-stacks/runtime-component-operator/blob/main/doc/user-guide-v1.adoc)

---

## Refer to [WLO's wiki](https://github.com/WASdev/websphere-liberty-operator/wiki#new-features-in-162) for details and configuration samples for the new features in 1.6.2.