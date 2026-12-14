# Fragnet (Ansible)

![lint](https://github.com/InformaticsMatters/fragnet-ansible/workflows/lint/badge.svg)

![GitHub tag (latest SemVer)](https://img.shields.io/github/v/tag/informaticsmatters/fragnet-ansible)

[![CodeFactor](https://www.codefactor.io/repository/github/informaticsmatters/fragnet-ansible/badge)](https://www.codefactor.io/repository/github/informaticsmatters/fragnet-ansible)

Ansible Roles (and playbooks) for the Kubernetes-based Fragnet Search/UI
projects, suitable for execution by [AWX].

This project contains two Ansible roles:-

*   **fragnet** (which is used for Depict, Search or UI deployment)
*   **fragnet-test**

>   Note: The Roles are designed to be executed from within our AWX server
    where credentials for the cluster (Kubernetes), Keycloak and Graph reside.
    If you're not running from AWX (discouraged) then you will need to provide
    values for the variables that would be injected by AWX.
 
As with all of our playbooks you can find the common user-defined variables
in each role's `defaults/main.yaml` and less common variables in
`vars/main.yaml`.

## Ansible Vault
The project uses files encrypted by Ansible Vault. AWX will inject
the vault secret but if you want to edit or inspect the secret file
(`roles/fragnet/vars/pull-secrets.vault`) you will need
the vault key, which can be found in our **KeePass** application under
`fragnet-search -> Ansible Vault Password`: -

    $ ansible-vault edit roles/fragnet/vars/pull-secrets.vault

## fragnet role
As the search depends on a privately-hosted container image
(`registry.gitlab.com/informaticsmatters/fragnet-ui`) the playbook
creates a **Secret** object, used by the UI **Deployment** in its
**imagePullSecrets**. This secret allows Kubernetes to pull from the
GitLab container registry.

Refer to the [Fragnet UI] repository for details of how to pull
the image yourself and to our [documentation] on generating
secrets suitable for use as `imagePullSecrets`.

The Role has a number of playbooks: -

1.  `site-fragnet.yaml` (The main application deployment)
2.  `site-fragnet_add-route.yaml`
    (legacy as main playbook deploys an Ingress but still of some use)
3.  `site-fragnet_remove-route.yaml` 
    (legacy as main playbook deploys an Ingress but still of some use)

The main role deploys: -

-   A namespace/project and ServiceAccount
-   Various ConfigMaps
-   Roles and RoleBindings
-   Deployment, Service and Ingress

...and depends on our [infrastructure] project's Kubernetes
**Certificate Manager** to generate https certificates.

### Fragnet Search authentication
From version **0.7.0** the `fragnet-search` image validates Keycloak tokens
itself and no longer contains the (unsupported) Keycloak Tomcat adapter.
It only needs the `keycloak.json` file, which the role mounts from the
`keycloak` ConfigMap. The role does not support older images.

>   An older image runs **without authentication** with this role.
    So, after deploying search, the role checks (using the public URL)
    that a request without a token gets a `401` response, and fails if it doesn't.
    Set `fs_search_check_auth: no` to skip the check.

### Fragnet Search graph connection
The search application connects to the graph server set by `graph_server`
using the `graph_scheme`. You must set `graph_server` when you deploy search
(for example `graph-x.xchem-dev.diamond.ac.uk`). The role fails if it is not set.
The graph uses an SSL connection, so `graph_scheme` is `bolt+s` by default.
Set it to `bolt` for a graph without SSL.

The role reads the graph credentials from the `graph-secrets` Secret
in the `graph_namespace` namespace (by default `graph`).

The UI deployment is unaffected and still uses the `common` ConfigMap.

## fragnet-test role
The test playbook uses the Fragnet UI's API to run a number of queries
based on the Graph combination that's been deployed. So, if your
Fragnet-UI is deployed against a graph that was built with our
**combination 10** you'd run the tests with
`fragnet_deployed_graph_id: combination_10`.

The Role has one playbook: -

1.  `site-fragnet-test.yaml`

There are basic tests for the following fragment combinations: -

-   `combination_5`
-   `combination_6`
-   `combination_10`

### Creating new tests
If you deploy a new Graph combination you should prepare
a set of test results for the Availability Query the test runs.
This is simple and just requires you to create a file called
`roles/fragnet-saerch-test/vars/test_combination_<N>.yaml`
where `<N>` is the combination. The file should define two variables: -

-   `fragnet_expected_suppliers` to list all the expected suppliers in the
    database
-   `availability_tests` which is a map of molecules and results.

Use `test_combination_10.yaml` as the starting point of your new test.  

---

[awx]: https://github.com/ansible/awx
[documentation]: https://informaticsmatters.gitlab.io/documentation/process/dev-image-pull-secrets.html
[fragnet ui]: https://gitlab.com/informaticsmatters/fragnet-ui
[infrastructure]: https://github.com/InformaticsMatters/ansible-infrastructure
