Welcome to the HAC-dev QE fork of an [infra-deployments](https://github.com/redhat-appstudio/infra-deployments) repository.

The code from this repository is used to run the long-living RHTAP backend used for HAC-dev jobs. It serves mainly for e2e tests running in the PR check and complex scenarios running daily.

As this fork is totally under the QE control, it allows them to choose a specific version in case some breaking change is introduced. In the past, it was useful when the core introduced an incompatible Chrome version. It's also possible to add some additional code to this repo.

# Extra code
## GH Actions
### Merge upstream branches
Action [link](https://github.com/redhat-hac-qe/infra-deployments/actions/workflows/sync.yml) | Definition [link](https://github.com/redhat-hac-qe/infra-deployments/blob/main/.github/workflows/sync.yml)

This action synchronizes the upstream `main` branch with our `main` one. We use a `preview.sh` script with the `main` branch to deploy the backend for HAC-dev tests, which results in the backend watching the `main-next` branch. That means that the `Merge upstream branches` job is just updating the `main` branch, but the backend on the cluster is not updated.
 
### Bootstrap cluster
Action [link](https://github.com/redhat-hac-qe/infra-deployments/actions/workflows/bootstrap-cluster.yml) | Definition [link](https://github.com/redhat-hac-qe/infra-deployments/blob/main/.github/workflows/bootstrap-cluster.yml)

This job bootstraps RHTAP backend on a cluster used for PR checks. It is mainly used to update the current version of the backend but also may be used to deploy the backend on a clean cluster in case the current one is destroyed. The code there also serves as a knowledge base for the setup of the testing cluster.

## Pact broker deployment scripts
Pact broker is a database for [contract testing](https://github.com/openshift/hac-dev/blob/main/pactTests.md) between HAC-dev and other components. As it has to exist on some long-running cluster and is maintained by HAC-dev QE, it was decided to place it here. There is [ApplicationSet](https://github.com/redhat-hac-qe/infra-deployments/tree/main/argo-cd-apps/base/host/optional/infra-deployments/hac-pact-broker) described and [deployment yamls](https://github.com/redhat-hac-qe/infra-deployments/tree/main/components/hac-pact-broker) live there. The script for the [secret creation](https://github.com/redhat-hac-qe/infra-deployments/blob/main/hack/secret-creator/create-pact-broker-secret.sh) was also added to the `hack` folder. Using these resources, Pact broker can be deployed on any other cluster, if needed. The current Pact broker lives [here](https://pact-broker-hac-pact-broker.apps.hac-devsandbox.5unc.p1.openshiftapps.com/). Ping kfoniok in case you need access and don't have credentials.

Related to the Pact broker deployment, there are some changes done in the `hack/bootstrap-cluster.sh`, `hack/bootstrap-host-cluster.sh`, `hack/preview-template.env` and `hack/preview.sh` files to include the broker as part of the application set maintained by ArgoCD. Those changes may cause the merge conflict during the `Merge upstream branches` job.

# Troubleshooting & Known issues
## Bootstrap job failing
If the bootstrap job is failing, check the status of all applications in the ArgoCD. You can also check the `Home -> Overview` page on the cluster to see the `Cluster inventory -> Pods` section. If there are some pods crashing, they should be found there. 

## Subscription issues
It probably happens sometimes when the update of some operator fails. It results in two operators existing, one old and one new, having conflict with the subscription as they are cross-pointing to it.

### Symptoms
```
constraints not satisfiable:
...
originate from package <package>, clusterserviceversion
<operator> exists and is not referenced by a subscription, subscription <subscription> requires at least one of ...
```

### Solution
Go to the `openshift-operator-lifecycle-manager` namespace and restart both the `catalog-operator` and `olm-operator` pods as they sometimes keep cashed data that may prevent proper updates.

## Private repo authentication
The `shared-configuration-file` has to include a secret with an actual client ID and client secret of the GitHub OAuth application. The OAuth application used by tests is created under the `hac-test` GH test user. The password of this user is stored in [Vault](https://vault.ci.openshift.org/ui/vault/secrets/kv/show/selfservice/hac-dev/periodic-tests). 

## Toolchain stops provisioning users
Maybe be caused by reaching the limit of resources for auto-approval - by default set to 80%. You can check the resources consumption by running:
```
oc get toolchainstatus -n toolchain-host-operator -o yaml
```

## Keycloak stops provisioning users
Keycloak stops serving new users for the PR check jobs. The PostgreSQL database is outdated and not able to update (10 -> 13). It's not clear why is it happening if it was already fixed once.

### Symptoms
In the PR check, you can see this instead of user provisioning:
```
 # Call the keycloak API and add a user
 B64_USER=$(oc get secret ${ENV_NAME}-keycloak -o json | jq '.data.username'| tr -d '"')
 B64_PASS=$(oc get secret ${ENV_NAME}-keycloak -o json | jq '.data.password' | tr -d '"')
 # These ENVs are populated in the Jenkins job by Vault secrets
 python tmp/keycloak.py $HAC_KC_SSO_URL $HAC_KC_USERNAME $HAC_KC_PASSWORD $B64_USER $B64_PASS $HAC_KC_REGISTRATION
 Traceback (most recent call last):
   File "/var/lib/jenkins/workspace/openshift-hac-dev-pr-check/build/container_workspace/.bonfire_venv/lib64/python3.6/site-packages/requests/models.py", line 910, in json
     return complexjson.loads(self.text, **kwargs)
   File "/usr/lib64/python3.6/json/__init__.py", line 354, in loads
     return _default_decoder.decode(s)
   File "/usr/lib64/python3.6/json/decoder.py", line 339, in decode
     obj, end = self.raw_decode(s, idx=_w(s, 0).end())
   File "/usr/lib64/python3.6/json/decoder.py", line 357, in raw_decode
     raise JSONDecodeError("Expecting value", s, err.value) from None
 json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

### Solution
Check the `dev-sso` namespace in the cluster or in ArgoCD, there should be pods failing. The pod should be in the CrashLoopBackoff and should have logs:
```
Incompatible data directory.  This container image provides
PostgreSQL '13', but data directory is of
version '10'.
This image supports automatic data directory upgrade from
'12', please _carefully_ consult image documentation
about how to use the '$POSTGRESQL_UPGRADE' startup option.
``` 
The $POSTGRESQL_UPGRADE option is not suitable for us as ArgoCD is preventing us from doing changes to relevant files. The only fix is to remove `PersistentVolumeClaim` and `PersistentVolume` hosting the Postgre database. You can find those in `Storage` section. There is one and only PVC in dev-sso namespace, but be sure to remove the PV with the `keycloak-postgresql-claim` Claim. If you remove those, you have to manually remove `finalizers` from their yamls. Otherwise, they stay there in a Terminating state forever.

## SPI update fails
From time to time, during the SPI update, the Vault is sealed and prevents the update to finish. In the Bootstrap job, there is a step to unseal a Vault in case of the Bootstrap job failure. To do that manually, go to the `spi-vault` namespace, and in the pod terminal, run the `/vault/userconfig/scripts/poststart.sh` script.

# Access to the cluster
To get access to the [cluster](https://console-openshift-console.apps.hac-devsandbox.5unc.p1.openshiftapps.com), ping kfoniok as she's the maintainer of the cluster. She will add your GitHub user ID to the cluster setup and invite your GitHub user to `hac-devsandbox` organization. Once you accept the invite, the cluster should be accessible to you.

# Create a new virtual k8s cluster for HAC e2e test.

1. Log in to the OC server using oc login.
1. Copy and run bellow script to create a new vCluster : 
```
cat > "values.yaml" << EOF
openshift:
  enable: true
sync:
  networkpolicies:
    enabled: true
  serviceaccounts:
    enabled: true
  services:
    syncServiceSelector: true
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
EOF

export VC_MANAGED=vc-e2e
echo "-- Creating a vcluster to import as a managed cluster"
oc create ns ${VC_MANAGED}

vcluster create ${VC_MANAGED} --connect=false --expose -f values.yaml --namespace=${VC_MANAGED}

echo "--- Export vcluster kubeconfig for managed cluster"
vcluster connect ${VC_MANAGED} --namespace="${VC_MANAGED}" --service-account=kube-system/admin --token-expiration=0 --cluster-role cluster-admin --update-current=false --insecure --kube-config=./${VC_MANAGED}.kubeconfig
```

3. Retrieve the encoded vCluster kubeconfig and store it in the "vc-kubeconfig" vault key:
```
cat ./vc-e2e.kubeconfig | base64
```
4. To delete the vCluster and namespace, use the following commands: 
```
vcluster delete  vc-e2e
oc delete ns vc-e2e
```

# Contact
In case of any problems, feel free to contact kfoniok, jrichter or skhileri. You can also reach them on the `hac-dev-qe` slack channel.
