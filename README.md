# uv-issue-15417

Replicate issue by running the following

```bash
uv remove vsphere-automation-sdk #Stupid requirement of the package
uv sync
uv add git+https://github.com/vmware/vsphere-automation-sdk-python.git
```
