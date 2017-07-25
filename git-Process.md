## The following is the process for fetching, editing and pushing back code

* git clone git@github.com:intel-hpdd/gui.git
* cd gui
* git branch                    <-- List the current branches
* git branch my-new-branch      <-- Create a new branch called, my-new-branch
* git checkout my-new-branch    <-- Change to the branch
 
*  Modify, delete, add code
 
* git commit -s -m "This is my fix"
 
## To sync with the origin:
* git remote -v                <-- List the current origin
* git checkout master
* git pull  --rebase           <-- fetch and rebase (Instead of fetch and merge)
* git checkout my-new-branch
* git rebase master            <-- Put your changes on top of what everyone else has done
 
* git push origin my-new-branch