
Git’i aşağıdaki siteden indirebilirsiniz.

[Git download](https://git-scm.com/)



| Git komut     | Açıklama           |
| ------------- |:-------------:|
|git init     	|Folder’ı git’e initialize eder.|
|git status  	|Dosyaların statüsünü gösterir.|
|git add	|Dosl|
|git commit  -m ‘initial commit’|	|
|git branch   name	|Yeni branch yaratır|
|git checkout name	|Başka bir branch ile çalışmayı sağlar(swich)|
|git merge name	|Merge işlemi yapar|
|git branch name -d	|Branch’i normal siler|
|git branch name -D	|Branch’i force’layarak siler|
|git log	|History’i gösterir|
|git revert commit_id	|commit id sil ile geri alır commit id ler get log komutu ile öğrenilir.|
|git rm –-cached name.uzanti	|Stage’a add ile eklene dosyayı geri alır.|
|git reset HEAD <file>.	|Stage’a add ile eklene dosyayı geri alır.|
|git restore  <file>	|Ustage olan local değişiklikleri geri alır.|
|git push -u origin |feature_branch_name	Remote da değişklikleri gönderir.|
	
	
**cat>> .gitignore**  gitignore dosyası yaratır.

**cat .gitignore**   dosya içersindekileri terminal ekranına yazar.
 
**git clone** https://github.com/git/git


# github

Github locak bilgisayarınıza bağlamak için aşağıdaki adımları izlemeniz gerekiyor.  

Sometimes when clone a remote repository from github.com, you may see below error.  
D:\Project\Playground\GitBisect>git clone git@github.com:bradleyboy/bisectercise.git  
Cloning into 'bisectercise'...  
git@github.com: Permission denied (publickey).  
fatal: Could not read from remote repository.  

Please make sure you have the correct access rights  
and the repository exists.  

The issue occurs when there is no key on your machine which is associated with your github account.  
To fix the issue, please go to ~/.ssh and check  whether you have correct private and public key  
generated and stored and associate them with your github account.  

If there is no key in .ssh folder, you can run below command to generate the key pairs.  




	
	
	
