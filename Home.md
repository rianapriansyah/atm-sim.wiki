Welcome to the atm-sim wiki!

Follow the tutorial at this [page](https://github.com/Mitrais/java-bootcamp-working/wiki/Guidance)
=================================================
In this wiki, I'll show step by step according to what I have done. 

1. In your browser, go to Github page and create your Github account. (I am assuming that you already have one so you can skip this one).
2. Create a new remote repo from Github page. You’ll have an option there to initialize the repository with a README file, but in my case, I choose not to do it.
3. Open a new terminal and create a new directory that you wish to be working on (choose the most convenient location in your machine) as a workspace for your java project. 
You can use mkdir command to do this. 

`C:\Users\rian_a\CDC>mkdir directoryname`

4. Still in your terminal, change your current work directory to be the new directory that you have created in the previous step. 

`C:\Users\rian_a\CDC>cd directoryname`

5. Create new Readme.md file in your current directory

`C:\Users\rian_a\CDC\directoryname>echo "# ATM Simulation" >> README.md`

6. Set the current directory as a local repository using `git init` and then add Readme.md to the staging area by typing `git add README.md`

7. Now it's time to commit the changes in the staging area. We can simply achieve this by typing `git commit -m "Commit message"`

8. After committing the changes, then push our local repo to the remote repository. See no. 2 above. For the first time, we have to our machine where is the remote repository located. After that, we then push the local repo to the remote repo and targetting the branch of it.

`
git remote add origin https://github.com/yourusername/your-repo-name.git
`

`
git push -u origin master
`

9. Use your favourite IDEA (IntelijIDEA, Eclipse, Netbeans, etc) to start working with your project.


***

That's all that I can say.

Cheerio