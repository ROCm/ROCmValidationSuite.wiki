Nightly builds are configured on box `prj47-rack-07` in folder `/work/rvsnightly`

In order to re-create overnight build setup please follow these steps:

1. checkout latest develop branch
2. copy files `rvsnightly.sh` and `rvs_ctest_nightly.cmake` into your build folder
3. add chron task by typing `chrontab -e` and edit setting to include:

    `0 23 * * * /work/rvsnightly/rvsnightly.sh`

4. If you want to add additional configurations/branches, add corresponding steps by editing `rvsnightly.sh`
