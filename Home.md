# Code Managers:<br>
**EMC Operational Development Branch:** Yali Mao (EMC) <br>
**Other:** Huiya Chuang (EMC)<br>

# Update your branch at your fork with master at original repository<br>
* Enter the clone of your fork
* checkout your feature branch<br>
`git checkout your_branch`<br>

* Add upstream and sync<br>
`git remote add upstream git@github.com:NOAA-EMC/EMC_gfs_wafs.git`<br>
`git fetch upstream`<br>
`git merge upstream/master`<br>
`git push origin`<br>