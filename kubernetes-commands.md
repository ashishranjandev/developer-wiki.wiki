###Initiate Simplification

```
alias k=kubectl
```

Kubectl context and configuration

Set which Kubernetes cluster `kubectl` communicates with and modifies configuration

```shell
k config view # Show Merged kubeconfig settings.

# use multiple kubeconfig files at the same time and view merged config
KUBECONFIG=~/.kube/config:~/.kube/kubconfig2 

k config view

# get the password for the e2e user
k config view -o jsonpath='{.users[?(@.name == "e2e")].user.password}'

k config view -o jsonpath='{.users[].name}'    # display the first user
k config view -o jsonpath='{.users[*].name}'   # get a list of users
k config get-contexts                          # display list of contexts 
k config current-context                       # display the current-context
k config use-context my-cluster-name           # set the default context to my-cluster-name

# add a new user to your kubeconf that supports basic auth
k config set-credentials kubeuser/foo.kubernetes.com --username=kubeuser --password=kubepassword

# permanently save the namespace for all subsequent k commands in that context.
k config set-context --current --namespace=ggckad-s2

# set a context utilizing a specific username and namespace.
k config set-context gce --user=cluster-admin --namespace=foo \
  && k config use-context gce

k config unset users.foo                       # delete user foo
```