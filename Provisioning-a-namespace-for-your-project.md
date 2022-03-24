Each project should run in its own namespace in Kubernetes. When you provision a namespace you get full access to managing that namespace through kubectl.

# How to provision a namespace

Provisioning a project is done by adding a few files to the repo and submitting and merging a pull request. 

## Clone and create a branch

First step is to clone the repo unless you've already done so. 
```
git clone git@github.com:Etimo/etimo-kubernetes.git
```

If you already have it cloned make sure you pull the latest main and then create a branch from there:
```
git checkout main
git pull
git checkout -b my-project
```

## Adding new project

To add a new project you first create a folder in the `projects/` folder. Give it an appropriate name. This will be the name of the namespace in Kubernetes.
```
mkdir projects/my-project
```

Then you need to add at least two files:
* `info.yaml` - describing all the participants in the project
* `staging.yaml` - describing the needed resources in the staging cluster

In a future state when we also need/use a production cluster a corresponding `production.yaml` should also be added if you intend to use separate environments for your project.

**I.e. for each environment that you want your namespace in, create a file called `<environment>.yaml` in your project folder.**

All environment files use the same schema (as of now).

### `info.yaml`
This file lists all the users that should have access to the namespace. The username is your **Github username** and must be a part of the Etimo organization. No other users are accepted.

Example:
```yaml
owners:
  - indrif
```

### `<environment>.yaml`
**This schema is a work in progress at the moment and is bound to change!**

This file lists the resources that you will need. At the moment there is support for the following resources:
* S3 compatible buckets

The following resources will be added later on:
* Managed databases (postgres and possibly others)

The format of the file looks like this:
```yaml
buckets:
  - bucket1
```


