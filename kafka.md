## Kafka Cluster

<img width="1216" height="555" alt="image" src="https://github.com/user-attachments/assets/7de4fe8b-2a46-4ed7-bc80-265c62a0e7a0" />

<p>Zookeper hangi broker'ın master olacağını belirler.Ayrıca zookeper hangi brokerları ayaktamı değilmi onları kontrol eder.Yeni kafka versiyonlarında zookeper yokture yerine kraft isminde bir yapı vardır.Craft kafka cluster'ın içerisinde konumlanmıştır.Eğer master broker çökerse zookeper veya kraft ayaktan brokerlar da birini master yapar.</p>

<p>Partition'ların hangi broker'lara dağıtılacağı ve hangi broker'ın o partition için "Lider" olacağı konusundaki nihai kararı ve yönetimi master broker yapar.</p>

## Kafka Broker

<img width="1133" height="593" alt="image" src="https://github.com/user-attachments/assets/ea8fdd7f-a648-4bae-af37-fef89de81b6b" />

## Topics

<p>Topic bir görevdir.</p>

<img width="872" height="386" alt="image" src="https://github.com/user-attachments/assets/9541368e-8048-4a8e-8acb-4b3943c99f39" />

## Topics,Partitions and Segments

<p>Broker'lar dan biri göçse bile topic'lerin partition'larının replica'ları diğer broker'lar var.Dolayısıylar bir broker göçse bile veri kaybı olmaz.</p>

<img width="1061" height="480" alt="image" src="https://github.com/user-attachments/assets/c0abe7c4-63f8-4411-8f03-a4fd4d8f9169" />

## How write the log

<p>Bir topic gönderilince topic kafka stream de sıraya koyulur.Görseldeki events dediğimiz yapı topic'dir.</p>

<img width="1059" height="263" alt="image" src="https://github.com/user-attachments/assets/2d2736d2-b6db-4b7d-b70d-b839b59e2256" />

## Data Elements

<p>Topic yapısı aşağıdaki gibidir:</p>

<img width="866" height="539" alt="image" src="https://github.com/user-attachments/assets/0f678dff-32bf-4ee9-8f9f-f99b3f52e343" />

## Replication

<img width="650" height="522" alt="image" src="https://github.com/user-attachments/assets/a1f65c80-ba38-4fa6-9a11-2d70866ba420" />
