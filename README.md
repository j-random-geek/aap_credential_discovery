# AAP Credential Discovery

This repository contains a playbook and associated roles that attempt to discover
where credentials are used in AAP, and which credentials are potentially\* unused. It
uses the AAP REST API to discover credentials and where they are configured to be used.

The output is a CSV file (`../aap_credentials.csv` by default; see Variables below for
information on changing this).

\* Note that a credential may be identified as unused when it is not associated with an
object such as job template or project, but it may still be used via `prompt on launch`
for credentials in a job template. Apply caution before deleting "unused" credentials.

This tool has been tested on AAP 2.6 and 2.7.

## Dependencies

This tool depends on the following Galaxy collections:

```yaml
collections:
  - name: ansible.controller  # Make sure to use a version appropriate to your AAP instance
  - name: community.general
```

The `jmespath` Python module is also required.

## Variables

Two environment variables are mandatory:

- `AAP_HOSTNAME`: The base URL of your AAP instance, e.g.
  `https://gateway.aap.local.domain`
- `AAP_TOKEN`: An Oauth2 token with systemwide read access, e.g. a token generated
  by a platform administrator.

An optional variable can be used to disable SSL validation when connecting to the AAP API:

`AAP_VALIDATE_CERTS`: Set to `false` if your AAP instance uses SSL certificates that are
not recognised by the system on which you run the tool.

For convenience, the file `aap_creds.sh` can be modified and used to set these variables.

An optional parameter, `output_file`, can be set as an extravar to control where the
output CSV file is written. This defaults to `../aap_credentials.csv`.

## Invocation

To use this tool, set the `AAP_HOSTNAME` and `AAP_TOKEN` environment variables, then
run the tool as follows:

```shell
ansible-playbook playbook.yml
```

If you need to turn off SSL validation, this will work:

```shell
AAP_VALIDATE_CERTS=false ansible-playbook playbook.yml
```

If you want to specify the location of the output CSV file, do so as follows:

```shell
ansible-playbook playbook.yml -e output_file=/tmp/credentials.csv
```
