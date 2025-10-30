These instructions will help you run ASLprep (https://aslprep.readthedocs.io/en/latest/) in Compute Canada. ASLPrep is a pipeline that processes Arterial Spin Labeling (ASL) data to obtain Cerebral Blood Flow (CBF) maps.

## Content:

1. Installing ASLprep
2. Running ASLprep on a test subject
3. Running ASLprep in parallel

preparing dataset

### 1. Installing ASLprep

ASLprep documentation recommends installing the container. Think of a container as a box (environment) that has all the software you will need. Here, we use Apptainer as the container platform designed for high-performance computing clusters (HPCs). To install the ASLprep you can run:

`apptainer build aslprep-<version>.sif docker://pennlinc/aslprep:<version>`

For example, in [Trillium](https://docs.alliancecan.ca/wiki/Trillium) run:

`apptainer build aslprep-25.1.0.sif docker://pennlinc/aslprep:25.1.0`



