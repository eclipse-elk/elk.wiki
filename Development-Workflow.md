Once you [[have everything set up|Setting Everything Up]] it is time to start getting your hands at the code. The exact steps depend on how you have set up your development environment and your taste in things (and stuff), but here's what you will generally want to do.

1. **Set Up an Eclipse Installation**

   This used to be rather hard, but thankfully people have seen that problem and started to do something about it. The result is the _Oomph Eclipse Installer_. The easiest way now is to go [to the Eclipse Downloads page](https://www.eclipse.org/downloads/index.php) and click the prominent _Download_ button there. Execute the installer and [[follow this guide|Installing With Oomph]] (includes pictures!).

1. **Find a Git Repository to Work With**

   While working you will probably want to create a bunch of commits and push them to a repository. However, our installer by default simply clones our official ELK repository at GitHub, which you don't have permission to write to. What you will want to do, thus, is to get your hands on another GitHub repository that you do have permission to write to. The best way is to simply fork our main repository by clicking the _Fork_ link at the upper right corner of [our repository page](https://github.com/eclipse/elk). Add your new repository as a second remote to your local clone and push your commits there.

1. **Tickets**

1. **Proper Commit Messages**

1. **Contributing Your Code**

   To actually contribute your code to the ELK project, go [to our pull requests page](https://github.com/eclipse/elk/pulls) and click _New pull request_. Since you want us to pull in changes from your fork, click the _Compare across forks_ link and select the branch that contains the relevant changes. We will then review your code. Chances are that we will reject your pull request on your first try and ask you to make some changes. Don't let that discourage you (also, we try to be nice about it). Simply make the changes and create another pull request.