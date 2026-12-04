## BiocJobs wrappers

This repository provides wrappers for Bioconductor tools that can be used with workflow managers such as [Nextflow](https://www.nextflow.io/) and [Galaxy](https://galaxyproject.org/).

## Usage

For an example of how to use these Nextflow modules in a working pipeline, see the [`main.nf`](https://github.com/kevinrue/biofair-nextflow-pipeline/blob/main/main.nf) file in the [biofair-nextflow-pipeline repository](https://github.com/kevinrue/biofair-nextflow-pipeline).

## Testing

Galaxy wrappers are tested through GitHub Actions in their respective Bioconductor package repositories.
For example, see this [DropletUtils workflow run](https://github.com/kevinrue/DropletUtils/actions/runs/38604165606).
