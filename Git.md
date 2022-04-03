
[Terminal Komutları](#Terminal-Komutları)

[Git ignore dosyası oluşturma](#Git-ignore-dosyası-oluşturma)

[Head](#Head)

[Fast Forwarding](#Fast-Forwarding)

[Stash](#Stash)

[Check out ile önceki commitlere gitme](#Check-out-ile-önceki-commitlere-gitme)

[reset and revert](#reset-and-revert)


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


## github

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


D:\Project\Playground\GitBisect>ssh-keygen -t rsa -b 2048 -C "github_email_account"  
Generating public/private rsa key pair.  
Enter file in which to save the key (C:\Users\pike6/.ssh/id_rsa):  
Enter passphrase (empty for no passphrase):  
Enter same passphrase again:  
Your identification has been saved in C:\Users\pike6/.ssh/id_rsa.  
Your public key has been saved in C:\Users\pike6/.ssh/id_rsa.pub.  
The key fingerprint is:  
SHA256:mOCNcDb4Te+S+bCcKfreoH0Or7QMgRc1iXMFw2GwOeo github_email_account  
The key's randomart image is:  
+---[RSA 2048]----+  
|  .+B=.          |  
|  o*+o           |  
|  Bo= .          |  
| o O B +         |  
|o o + = S        |  
|.. .   +         |  
| E. + = .        |  
|   *.B.B         |  
|  o+B=O .        |  
+----[SHA256]-----+  
You will see the RSA private and public are generated in .ssh folder.  

![id_rsa](https://github.com/erkan4534/image/blob/main/id_rsa.png)  
Open id_rsa.pub and copy the content and add a new key in your github account profile setting.

![ssh_keys](https://github.com/erkan4534/image/blob/main/ssh_keys.png)

Once the key is added, you can try to clone the repository again. And now you should be able to see the repository can be cloned successfully.  

D:\Project\Playground\GitBisect>git clone git@github.com:bradleyboy/bisectercise.git  
Cloning into 'bisectercise'...  
remote: Enumerating objects: 304, done.  
Receiving objects:  47% remote: Total 304 (delta 0), reused 0 (delta 0), pack-reused 304  
Receiving objects: 100% (304/304), 29.88 KiB | 111.00 KiB/s, done.  
Resolving deltas: 100% (97/97), done.  


**git remote rm origin** = remote origini local git den silmek için kullanılmaktadır.

**git push -u origin master** = remote makinaya puslamak için kullanılan komuttur.

**git clone git@github.com:erkan4534/myProject.git** = projeyi local bilgisayara indirmek için kullanılır


## GIT Cheat Sheet
 
**init** — Create an empty GIT repository in your development directory

   1.Go to directory  
   2.git init 
 
**status** — Show the current state of the repository including un-added and un-committed files  
      •git status  
 
**add** — Add a file to the repository staging area  
      1.Create a file, e.g. file.txt  
      2.git add file.txt  
Add all new or changed files to the repository staging area (the period means all)  
     •git add .  
**commit** — Commit all changes to the repository for first time (-m means message)  
     •git commit –m “Initial commit”  
Commit all changes to the repository for later activities  
     •git commit –m “Description of changes being made to project”  
**branch** — Create a new branch of the project  
     1.Choose a name for the new branch (original branch is master), e.g. test  
     2.git branch test  
List all branches (* appears next to current branch)  
    •git branch  
**checkout** — Switch branches and check-out all files (e.g. to test branch)  
    •git checkout test  
Create a new branch and check-out files in one command  
    •git checkout –b test  
**merge** — Merge two branches together (go to the destination branch first, e.g. master)  
    1.git checkout master  
    2.git merge test  
**(delete)** — Delete a branch that you no longer need (e.g. after a merge)  
    •git branch test –d  
Or to force the delete:  
    •git branch test –D  
**log** — View commit history (including long commit ID numbers)  
    •git log  
**revert** — Revert all files back to a previous commit point  
    •git revert <long commit ID from the log command>  
**rm -cache**
    •Removes cache from a specific file so that it can be added to the .gitignore

**git reset --hard HEAD~1**

Delete the most recent commit:

**git reset --soft HEAD~1**

Delete the most recent commit, without destroying the work you've done:

***
<p>Git bir versiyon kontrol sistemidir.</p>

<p>Linus Benedict Torvalds git'i geliştiren adam aynı zamanda linux'u da geliştirmiştir.</p>

## Terminal Komutları

| Komut(command)                | Explain       
| -------------                 |:-------------:|
| git --version                 | Version bilgisini verir.                                       |
| ls                            | içersinde bulunduğumuz dizini listeler.                        | 
| pwd(print working directory)  | Hangi dizinde olduğunuzu anlamak için kullanılan komuttur dur. |
| Clear                         | Ekranı temizler.                                               |    
| git+enter                     | Git de kullanılan komutlar listelenir.                         | 
| mkdir                         | Dosya oluşturur. Örnek <b>mkdir gitKursu</b>                   |                 
| touch                         | Dosya oluşturur. Örnek  <b>touch not.txt</b>                   |
| rm                            | Dosyayı siler. Örnek  <b>rm not.txt</b>                        |
| rm -rf                        | Klasörü siler. Örnek  <b>rm -rf GitKursu</b>                   |


<p>Git de default kullanıcı ve email tanıtmak için aşağıdaki komutlar kullanılır, böylelikle commit atınca bilgilerimiz history de görünecektir.</p>

<b>git config --global user.name "Erkan Yıldırım"</b>

<b>git config --global user.email erkanyildirim28@gmail.com</b>

<p>Mevcut email ve kullanıcıyı göstermek için aşağıdaki komutlar kullanılır, tek tek komut satırına yazıldıktan sonra enter ile ekranda mevcut email ve kullanıcı görünür.</p>

<b>git config --global user.email + enter</b>

<b>git config --global user.name + enter</b>

<p>Mevcut editör değişim komutunu aşağıdaki link'den görebilirsiniz.</p>

[git change editor](https://git-scm.com/book/en/v2/Appendix-C%3A-Git-Commands-Setup-and-Config)

<b>git init</b> İle bir kodu veya belgeyi git de artık takip etmek için bu komutu kullanırız. Kısacası bir projeyi ilk defa git'e almak gerekiyorsa bu komutu bir kere çalıştırırız. Çalıştıktan sonra .git klasörü oluşur bu klasörde ne zaman commit atıldığı hangi branch'lar olduğu vb. bilgiler mevcuttur.
Bu dosyayı silersek proje git'den çıkarılmış olur.

<b>git status</b> Güncel git durumunu gösterir. Eğer proje git'e tanıtılmamışsa bu proje git de değildir uyarısı verir. Ayrıca index area'ya (stage) atılacak dosyaları gösterir. 

<b>git add .</b> Dosyaları stage area'ya atar yani indexler.

<b>git commit –m "Initial commit"</b> Stage area'ya atılan dosyaları commit ile artık git'e atmış oluruz.

<b>git branch</b> mevcut brancları listeler.

<b>git branch feature</b> feature isminde yeni bir branch yaratır.

<b>git switch feature</b> git switch komutu branch değiştirmemizi sağlar bu komut ile birlikte feature ismindeki branch'a geçilmiş olur.

<b>git merge feature</b> git merge komutu mevcuttaki branch'ımıza feature branch'ı merge eder.

<b>git restore ornek.txt</b> git restore komutu ornek.txt dosyasındaki  add ile eklenmemiş(unstage) değişiklikleri geri alır.

<b>git checkout name or commit_id</b> git checkout komutu ile branch değiştirebiliriz veya commit id ile önceki commitlere gidebiliriz. 

## Git ignore dosyası oluşturma

.gitignore commitlenmesini istemediğimiz dosyaların belirtildiği dosyadır. Aşağıdaki adımlar ile .gitignore dosyası oluşturulur.

1-)Aşağıdaki komut ile gitignore dosyası oluşturulur .gitignore ismi yanlış yazılmamalıdır aksi taktirde git ignore dosyasını tanımaz.
<b>touch .gitignore</b>

2-)Ardında oluşan .gitignore dosyası içerisine commit'lenmesini istemediğimiz dosya isimleri yazılır. 

Not: internette projesiniz için örnek ignore template dosyası bulabilirsiniz. Örneği aşağıdaki link de bulabilirsiniz.

[Örnek git ignore template](https://gist.github.com/JonathanGawrych/32afe529fd519a7312df)

***
## Head
Head hem güncelle konumumuzu yani hangi branch da olduğumuzu hem de güncel commit'imizi gösterir.

***
## Fast Forwarding

Masterda olmayan bir geliştirmeyi feature branch üzerinde yaparak direk master'a merge etmeye denir,bu merge şeklinde commit gerekmez direk otomatik commit atılmış olur.

![image](https://user-images.githubusercontent.com/8522891/160796884-725f454c-e0bf-48d5-a7ad-60ff420b9509.png)

![image](https://user-images.githubusercontent.com/8522891/160796646-1267806f-e228-47d6-9cd3-d65345f7f4fd.png)

## Stash

<b>git stash</b> stage deki ve unstage'deki değişklikleri commitlemeye gerek kalmadan saklamaya yarar.Komut çalışınca geriye her bir stash için id döner.

<b>git stash list</b> sistemde ne kadar stash yapılmış bütün stash id'leri listeler.

<b>git stash pop</b> sistemdeki stash listesindeki en son stash'i getirir ve en son stash'i siler.

<b>git stash clear</b> sistemdeki tüm stash'leri bellekten siler.

<b>git stash apply</b> sistemdeki stash listesindeki en son stash'i getirir ve stash'i bellekten silmez.

<b>git stash apply stash@{1}</b> sistemdeki stash listesindeki istediğimiz stash'i apply dan sonra id yazarak getirebiliriz yine stash bellekten silinmez.

## Check out ile önceki commitlere gitme

Git de <b>git checkout</b> komutu ile branch değiştirebiliriz veya commit id ile önceki commitlere gidebiliriz.

![image](https://user-images.githubusercontent.com/8522891/161388023-fe9c8c83-0823-4fa7-bfa8-79008edc0b25.png)

<p>Önceki commit'e geçince head artık bulunduğumuz commit noktasında da olmayacaktır, geri gittiğimiz commit noktasında Detached HEAD olarak gelecektir, bunun anlamı branch'in bulunduğu son commit de değilim demektir. Bu noktadan sonra istersek yeni branch açabiliriz veya eski konumumuza switch ile branch ismini yazarak dönebiliriz.</p>

![image](https://user-images.githubusercontent.com/8522891/161388071-e4c2d40a-d006-4c5f-a3d1-f5e2019965d8.png)

![image](https://user-images.githubusercontent.com/8522891/161388095-99c67c38-4b5b-4ddd-b090-b777498f7dfd.png)

![image](https://user-images.githubusercontent.com/8522891/161388601-fd989d7c-e5ce-4e27-9426-0dad417d158e.png)

***

## reset and revert

![image](https://user-images.githubusercontent.com/8522891/160274730-5fb3302e-c73c-46f1-87e7-f80282014733.png)

![image](https://user-images.githubusercontent.com/8522891/160274746-29ef309d-3b52-41ce-9175-7d4466b61f8a.png)

![image](https://user-images.githubusercontent.com/8522891/160274777-b1252a6a-742f-4fe3-a849-167ef9652321.png)

![image](https://user-images.githubusercontent.com/8522891/160275272-a951e54a-a8a4-4748-928d-f194c64d28b4.png)

![image](https://user-images.githubusercontent.com/8522891/160768433-0b2f7137-c203-4226-8215-1ed61f756803.png)

