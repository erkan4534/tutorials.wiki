
[Terminal Komutları](#Terminal-Komutları)

[Git ignore dosyası oluşturma](#Git-ignore-dosyası-oluşturma)

[Head](#Head)

[Fast Forwarding](#Fast-Forwarding)

[Stash](#Stash)

[Check out ile önceki commitlere gitme](#Check-out-ile-önceki-commitlere-gitme)

[Reset and revert](#Reset-and-revert)



|git branch name -d	|Branch’i normal siler|
|git branch name -D	|Branch’i force’layarak siler|
|git revert commit_id	|commit id sil ile geri alır commit id ler get log komutu ile öğrenilir.|
|git rm –-cached name.uzanti	|Stage’a add ile eklene dosyayı geri alır.|
|git reset HEAD <file>.	|Stage’a add ile eklene dosyayı geri alır.|
|git restore  <file>	|Ustage olan local değişiklikleri geri alır.|
|git push -u origin |feature_branch_name	Remote da değişklikleri gönderir.|
	
	
**cat>> .gitignore**  gitignore dosyası yaratır.

**cat .gitignore**   dosya içersindekileri terminal ekranına yazar.
 
**git clone** https://github.com/git/git


## Github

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
   
**checkout** — Switch branches and check-out all files (e.g. to test branch)  
    •git checkout test  
Create a new branch and check-out files in one command  
    •git checkout –b test  
**(delete)** — Delete a branch that you no longer need (e.g. after a merge)  
    •git branch test –d  
Or to force the delete:  
    •git branch test –D  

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

<b>git status</b> güncel git durumunu gösterir. Eğer proje git'e tanıtılmamışsa bu proje git de değildir uyarısı verir. Ayrıca index area'ya (stage) atılacak dosyaları gösterir. 

<b>git add .</b> Dosyaları stage area'ya atar yani indexler.

![image](https://user-images.githubusercontent.com/8522891/160274777-b1252a6a-742f-4fe3-a849-167ef9652321.png)

<b>git commit –m "Initial commit"</b> Stage area'ya atılan dosyaları commit ile artık git'e atmış oluruz.

![image](https://user-images.githubusercontent.com/8522891/160275272-a951e54a-a8a4-4748-928d-f194c64d28b4.png)

<b>git branch</b> mevcut brancları listeler.

<b>git branch feature</b> feature isminde yeni bir branch yaratır.

<b>git switch feature</b> git switch komutu branch değiştirmemizi sağlar bu komut ile birlikte feature ismindeki branch'a geçilmiş olur.

<b>git merge feature</b> git merge komutu mevcuttaki branch'ımıza feature branch'ı merge eder.

<b>git restore ornek.txt</b> git restore komutu ornek.txt dosyasındaki  add ile eklenmemiş(unstage) değişiklikleri geri alır.

<b>git checkout name or commit_id</b> git checkout komutu ile branch değiştirebiliriz veya commit id ile önceki commitlere gidebiliriz. 

<b>git log</b> bulunduğunuz branch'daki logları gösterir.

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

![image](https://user-images.githubusercontent.com/8522891/160768433-0b2f7137-c203-4226-8215-1ed61f756803.png)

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

## Reset and revert

<b>git reset</b> belirttiğimiz commit id den itibaren ön taraftaki commitler silinir ama datalar kalır eğer --hard ifadesi de kullanılırsa datalar da silinir.

![image](https://user-images.githubusercontent.com/8522891/161453014-1d93c295-eb43-4a9c-8aef-4f925ace66c7.png)

![image](https://user-images.githubusercontent.com/8522891/161453143-63839542-0123-4574-b6ee-64e9b94558cf.png)

**1.** ![image](https://user-images.githubusercontent.com/8522891/161453310-cc908bf8-acdf-4a4a-bbbb-d18ce8910d97.png)

**2.** ![image](https://user-images.githubusercontent.com/8522891/161453381-193b4265-494c-459b-8abc-35bd0ca0a28e.png)

<p><b>git resert --hard commit_id</b> komutu çalıştırılınca en son commitlenen kayıtlar belirtilen commit_id'ye kadar silinir.Loglara silinen commitler görünmez</p>

**3.** ![image](https://user-images.githubusercontent.com/8522891/161453330-dc3f88e9-d24a-4d0b-8459-cb3189252ccd.png)

<b>git revert commit_id</b> belirtilen commit_id branch dan çıkarılır ama commit logları history de görünür. Sıra ile commtilerin alınmasında fayda var aksi taktirde conflictler çıkabilir sonrasında merge etmek zorunda kalırsınız. Bu komut çalıştırılınca commit branch dan çıkar ve sisteme otomatik commit atılır bir daha commit atmamıza gerek kalmaz.

***
