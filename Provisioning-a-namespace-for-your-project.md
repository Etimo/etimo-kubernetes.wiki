Each project should run in its own namespace in Kubernetes. When you provision a namespace you get full access to managing that namespace through kubectl.

# How to provision a namespace

1. Clone the repo
  ```
  git clone git@github.com:Etimo/etimo-kubernetes.git
  ```
2. Create a branch for your project:
```
git checkout -b my-project
```
3. Add a new project template (read more below)
4. Commit and push
```
git add projects/my-project
git commit -m "feat: add project my-project"
```
5. Push the branch and open a PR!

- [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) - to be able to communicate with the cluster
