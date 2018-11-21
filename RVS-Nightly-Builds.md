## Configure
Nightly builds are configured on box `prj47-rack-07` in folder `/work/rvsnightly`

In order to re-create overnight build setup please follow these steps:

1. checkout latest develop branch
2. copy files `rvsnightly.sh` and `rvs_ctest_nightly.cmake` into your build folder
3. add cron job by typing `crontab -e` and edit settings to include:

    `0 23 * * * /work/rvsnightly/rvsnightly.sh`

4. If you want to add additional configurations/branches, add corresponding steps by editing `rvsnightly.sh`

## Check results

You may check results of nightly builds on this link:
[https://my.cdash.org/index.php?project=RVS](https://my.cdash.org/index.php?project=RVS)