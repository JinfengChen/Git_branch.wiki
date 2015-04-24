Welcome to the Git_branch wiki!

echo "create a new repository at local and remote"
#a = [1,2,3]
#
#for i in a:
#    print i
git init
git add test.py
git commit -m "test for git branch"
git remote add origin https://github.com/JinfengChen/Git_branch.git
git push -u origin master

echo "create local branch, update and push to remote"
#a = [1,2,3]
#add comments for new branch
#for i in a:
#    print i
#update a for new branch
#a.append(4)
#for i in a:
#    print i
#update for local branch
#a.append(5)
#for i in a:
#    print i
#update for local branch2
#a.append(6)
git checkout -b new_branch_2
git add test.py
git commit -m "local new branches2"
git remote add origin https://github.com/JinfengChen/Git_branch.git
git push -u origin new_branch_2

echo "list current branches"
git branch

echo "checkout/swith to branch and make update (file will change too)"
git checkout master
git add test.py
git commit -m "checkout"
git remote add origin https://github.com/JinfengChen/Git_branch.git
git push -u origin master

