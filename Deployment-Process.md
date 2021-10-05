## Update 2021-10-04
Now using cypress so diagram outdated (but still looks pretty at least)

***

When code is added to the repo there are various processes, most of which are automated, before appearing on the live site.

See the image below for an overview

![Deploy Process Image](https://i.ibb.co/sCCn58y/Deploy-Process.png)
[View Large Image](https://ibb.co/C66gJRh)

Details

1. Hooks   
Every commit goes through a pre-commit hook to enforce consistent code styles (taken from prettier), configured from the `.huskyrc`, `.lintstagedrc` and `.pretterrc` config files

2. Review   
If code is headed for `master` or `production` branches it must first be approved via review. anybody within the project can approve master code which will be seen on the dev site, only admins can approve code destined for production (live site)

3. Travis - build/test   
We use travis as our continuous integration platform of choice. All code contributed to any branch will trigger testing and build from travis, and only if it passes can it be merged into either of the protected branches. Full configuration can be found at `.travis.yml` 

4. Travis - deploy   
Deploy scripts are called if build process successful and the code has come from either `master` or `production` branches. The two branches have different scripts, with master using `scripts/deploy.dev.sh` and production `scripts/prod.sh`.

5. Firebase - deploy   
As the site is currently hosted on firebase the previous deploy scripts use firebase as a provider and handle deployment. If using a different platform this can easily be changed from `.travis.yml`. Depending on whether master or production branch triggered the deploy different firebase projects will be used (either the staging/dev site or production).