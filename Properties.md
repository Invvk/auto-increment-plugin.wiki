# List of properties
There are 2 types of properties, `aip.version.{NAME}` and `aip.git.{NAME}`. <br>
- version property contains information about the version itself `X.X.X` from major,minor, and patch.<br>
- git property contains information about commit name, time, and current branch.
## version
 - `aip.version.major`: **displays major version X.0.0**
 - `aip.version.minor`: **displays minor version 0.X.0**
 - `aip.version.patch`: **display patch version 0.0.X**
 - `aip.version.full`: **displays all the above combined as {major}.{minor}.{patch}**. 

Note: `aip.version.full` depends whether you enabled `commit` or/and `patch`

## git
 - `aip.git.commit.full`: **displays full commit name (hash)**
 - `aip.git.commit.cut`: **displays commit name but after it length was reduced by `commitLength` option** (default: 7)
 - `aip.git.time`: **displays commit time**
 - `aip.git.branch`: **displays commit's branch**

**NOTE: THIS PLUGIN ONLY GRABS THE LATEST COMMIT FROM THE CURRENT BRANCH**