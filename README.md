# ChRIS-tug

`tug` puts a full ChRIS on your machine, and moves ChRIS onto and off the ground it runs on: your laptop, a server, a cloud tenancy, an OpenShift cluster.


```
npx @fnndsc/tug
```

That one line starts tug on your machine and opens your browser on it. There is no login screen: being the person who started tug on this machine is the login. Press **NEW**, choose **HOST**, and tug brings up a complete ChRIS (CUBE, pfcon and their services) in the Docker or rootless podman you already have.

## What you need

- Docker, or podman running rootless with its socket on (`systemctl --user enable --now podman.socket`).
- Node.js 24 or later, for `npx`.

Nothing else: tug drives the container engine through its API, so neither `docker compose` nor `podman-compose` is needed.

## What it is

tug is the operator's door to the stratus layer of the mise stack. It runs the same ChRIS that stratus deploys everywhere, at the latest released CUBE and pfcon, so a ChRIS on a laptop is the ChRIS on a cluster.

| | porter | tug |
|---|---|---|
| Who it is for | people who use a ChRIS: data, feeds, analyses | the operator who builds and runs ChRIS |
| Its login | a ChRIS account | the ground's own credential: being the local user, your SSH key, a cloud API key |
| Where it listens | a public name, behind a trusted certificate | this machine only, never a public name |
| What it reaches | one ChRIS | every ChRIS this machine can reach, and the ground under them |

Neither login unlocks the other. A ChRIS account never reaches a cloud tenancy, and tug's credential is never a ChRIS account.

When tug holds credentials for a cloud tenancy (for Oracle Cloud, an `~/.oci/config`), the same screen lists the tenancy's Trusted Domains and builds new ones there: a virtual machine, or an OpenShift cluster sized COMPACT, BASIC or STANDARD.

## Reaching tug on another machine

tug never listens on a public address. To use the tug on a server, forward its port over SSH and open the address tug prints:

```
ssh -L 4182:localhost:4182 server
```

Your SSH key is the credential; nothing faces the internet.

## In CI

This repository is also a GitHub Action: it brings up a throwaway ChRIS for a plugin's tests and hands back its address and a user.

```yaml
- uses: HARBOR-Medical-AI/ChRIS-tug@main
  id: chris
- run: my-tests --cube ${{ steps.chris.outputs.cube-url }}
```

## Why "tug"

The mise stack is named after a harbour. A ChRIS is a vessel; the place each person works in it is their *berth*; *porter* meets people at the quay and carries them to their berth. A *tug* does the other job in a harbour: it moves the vessels themselves, pulling a ship into its berth and taking it out again. tug does that for ChRIS: it brings a ChRIS onto the ground it will stand on (your laptop, a server, a cloud machine, an OpenShift cluster) and takes it off again. porter is for the people aboard; tug is for the vessel. The name is just the word, not an acronym.

## Read on

- [docs/overview.adoc](docs/overview.adoc): what tug is, why it is separate from porter, and how a ChRIS comes up on the ground.
- [docs/howto.adoc](docs/howto.adoc): the tasks, step by step.
- [docs/docker.adoc](docs/docker.adoc): a ChRIS on Docker or podman from the command line, `minimal` or `complete`, with no web interface.
- [docs/cloud.adoc](docs/cloud.adoc): tug in a cloud tenancy: virtual machines, OpenShift sizes and growth, storage, public names, costs.
- [CONTRIBUTING.md](CONTRIBUTING.md): how changes are made.

tug's code lives in the [mise](https://github.com/HARBOR-Medical-AI/mise) repository (porter, stratus, chell, ARGUS). This repository holds what a user starts from: the launcher, the declaration of a local ChRIS, the GitHub Action, and the documentation.

## Licence

MIT. See [LICENSE](LICENSE). To cite tug, see [CITATION.cff](CITATION.cff).
