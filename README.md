Steps Performed 

Create directory or folder named task - mkdir task then , cd task 
Initialize git - git init 
Create README.md file and commit 
echo “My Tasks” > README.md
git add README.md 
git commit -m “Created readme file”     (Check git status)
Now Create 2 separate branches one is feature/login and one is feature/signup
git branch –list (used for see all the branches) 
Create 2 text Files named login and signup and put them in directory 
Add both files in respected branches 
A. switch to feature/login branch and add file login.txt in that and commit 
     git checkout feature/login → git add login.txt → git commit -m “Add Successfully”
B. switch to feature/signup branch add add file signup.txt in that and commit
     git checkout feature/signup → git add signup.txt → git commit -m “Add Successfully” 
Now Merge both branches to the Master Branch 
Note- Before moving for Merge , switch or checkout that branch in which we are going to merge both branches (master Branch) 
git merge feature/login  (Successfully Merge)
git merge feature/signup (Successfully Merge) 
