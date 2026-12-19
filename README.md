# Tugboat configuration files for Drupal.org

This repository contains a set of .tugboat/config.yml files to support different versions of Drupal core at Drupal.org.

## How it works

When a merge request is created against Drupal core, Drupal.org looks at either a matching branch at
https://github.com/TugboatQA/drupalorg/tree/master/drupal or otherwise picks the [default
configuration](https://github.com/TugboatQA/drupalorg/tree/master/drupal).

Each configuration file defines the set of commands to build the environment. Have a look at the default configuration
file (used by every core branch without its own directory) at
https://github.com/TugboatQA/drupalorg/blob/master/drupal/default/config.yml.

## Updating base previews

Each active core branch has a base preview in Tugboat. Base previews keep the configuration they were created with, so
after a configuration change is merged, create a new base preview for each branch that should use it. Refreshing or
rebuilding the existing one does not pick up the change.

Anyone with access to the Drupal core repository in Tugboat can do this with the [Tugboat
CLI](https://docs.tugboatqa.com/tugboat-cli/). From an up-to-date checkout of this repository, run:

```
tugboat create preview <branch> \
  repo=<repo-id> \
  type=branch \
  name=<branch> \
  config=drupal/default/config.yml \
  base=false \
  anchor=true \
  anchor_type=branch
```

- If the branch has its own directory, use that file for `config`, such as `drupal/11.x/config.yml`.
- Always include `anchor_type=branch`. Without it, Tugboat uses the new base preview for merge requests against every
  branch, not just this one.
- Once the new base preview is ready, delete the old one for that branch.

To test a configuration first, leave out `anchor` and `anchor_type`. If the preview builds correctly, turn it into the
base preview:

```
tugboat update <preview-id> anchor=true anchor_type=branch
```

The Drupal Association can also create a base preview from Drupal.org, which uses the configuration on `master`:

```
drush drupalorg-tugboat-build-base-preview drupal <branch>
```

This only queues the build, so check in Tugboat that it succeeds.

## Contributing

This is a public repository so if you find a bug or want to contribute a new feature, create and issue and/or a pull
request.
