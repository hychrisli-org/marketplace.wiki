### Setup 

Parent Repo: https://github.com/hychrisli-org/marketplace

#### 1. Fork (create your own repo copy)

Open master Repo and click fork on top right  
https://help.github.com/articles/fork-a-repo/  
<img src="https://github.com/hychrisli-org/flight-delay/blob/master/resource/fork-repo.png" width="350"/>

#### 2. git clone 
Clone your PERSONAL fork to local ( NOT the parent repo )  
https://help.github.com/articles/cloning-a-repository/  
<img src="https://github.com/hychrisli-org/flight-delay/blob/master/resource/git-clone.png" width="200"/>  

if clone by https, you will get password prompt every time you push commits from local to GitHub. SSH configuration is recommended  
(1). https://stackoverflow.com/questions/8588768/git-push-username-password-how-to-avoid  
(2). https://help.github.com/articles/connecting-to-github-with-ssh/

#### 3. (Optional) create branches in your fork
https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/  
<br/>

### Collaboration
#### Merge commits from your fork to parent repo
You will develop within your fork first, and then open a pull request to merge your code to parent repo  
https://help.github.com/articles/creating-a-pull-request/  
<img src="https://github.com/hychrisli-org/flight-delay/blob/master/resource/pull-request.png" height="70"/>  

#### Sync with the master branch of the parent repo
Setup the upstream, so when your local repo (personal fork) is out of sync, you can update your fork easily  
https://help.github.com/articles/syncing-a-fork/

```bash
   git remote add upstream git@github.com:hychrisli-org/marketplace.git
```   
or 
```bash
   git remote add upstream https://github.com/hychrisli-org/marketplace.git
``` 
To sync with with master repo, run `git fetch upstream` and `git pull upstream master`
