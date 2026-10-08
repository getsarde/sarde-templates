# Sarde site templates

Starting points for [Sarde](https://github.com/getsarde/sarde) sites, one folder per template. `sarde new site` downloads a template from this repository:

```bash
sarde new site my-course --template course
```

| Template | Folder | What it is |
|----------|--------|------------|
| `course` | [`course/`](course/) | A course website: courses with lessons and assignments, hands-on labs, announcements, and a GitHub Pages workflow. [Live demo](https://getsarde.github.io/sarde-templates/), [guide](https://getsarde.github.io/sarde/docs/teaching/course-template/). |

## Versions

A Sarde release fetches the tag of this repository that matches its minor version: Sarde 1.5.x uses `v1.5`. A tag means "every template in this repository builds with that Sarde release". `main` tracks Sarde's `main` branch and may use features that are not released yet; development builds of Sarde fetch it, and a release falls back to it with a warning when its tag does not exist.

Other ways to use a template:

| Command | Fetches |
|---------|---------|
| `sarde new site my-site --template course#main` | The `course` folder at `main` |
| `sarde new site my-site --template getsarde/sarde-templates/course#v1.5` | The same folder at a tag |
| `sarde new site my-site --template owner/repo/path` | A folder of any public GitHub repository |

Each template's `README.md` and `LICENSE` stay in this repository; everything else in the folder is copied into the new site. See [CLI Commands](https://getsarde.github.io/sarde/docs/reference/cli-commands/#template-sources) for the details.

## Adding a template

Add a folder with a `sarde.yaml` and its content, and a `README.md` describing it. CI builds every such folder with the latest Sarde release and with Sarde's `main`. To make the template available by name, add a row to the registry in the Sarde repository (`internal/sitetemplate/registry.go`).
