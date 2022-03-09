#### General information update

- repository community standard
  - description
  - issue
- contributing
  - commit standard template: task name+working content+issue id (if have)+complete percentage
  - PR standard template: phase name+developer name+task name
  - audit and complete PR on time
  - merging standard template: phase name+new release version+developer name+task name 
- branch standardization
  - branch building: everyone can only have one branch for the single repository, the branch can be built in the different directory for the personal task need
  - branch naming: the branch name should be set as "Developer Name"_"Task Name"
  - branch merging: the branch must be merged after the task completed

- project resource classification
  - transfer the code, notes and other wiki files from Teams files to Github
  - Make sure the resource of this repository only consists of Github and Teams
- release version standardization
  - once merging the branch, we need to generate a new tag for the repository release version
  - the tag version naming rule (xx.xx.xx) should follow the rules as below
    1. Major version (xx) : the big changes in the feature adding and hardware integration
    2. Minor version (xx) : the phase index
    3. Release (xx) :  the task index, if the task hasn't been completed but required to be merged due to irresistible factors, adding completion percentage after the release index

#### Customized information update

- PR and merging release version should be maintained at least for 3 releases
  - 00.01.01: whole code test and upload
  - 00.02.01: AGV navigation coding based on ROS
  - 00.02.02: AGV navigation algorithm optimization

- Transfer the ROS and ROS2 notes to repository for the AGV initial familiar and environment preparation, set as the README.md 

