Short note on what we did to migrate from BitBucket to GitHub.
1. create repo on github (from web interface)
1. move the repository, going through a bare repository in a local folder:

       git clone --mirror banskt@bitbucket.org:banskt/gxpred.git
       cd gxpred.git
       git remote set-url --push origin git@github.com:banskt/gxpred.git
       git push --mirror
