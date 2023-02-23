- Check the PR for adding NSF22: https://github.com/domino14/liwords/pull/1135
- Must also create the lexicon files: https://github.com/domino14/liwords/pull/1131
- Must update wolges-awsm for Wordsmog (update on ECS).
This change makes it possible to not have to update the code for wolges-awsm to add a new lexicon (probably):
https://github.com/andy-k/wolges-awsm/commit/948dadb76ef47e43d3cb0e31955c02df14ba9c06


Copy all lexicon files to ecs cluster and docker cp them into the EFS data volume:

![image](https://user-images.githubusercontent.com/585318/220814206-f526405c-f7e4-4629-9afe-c2b429b62d13.png)
