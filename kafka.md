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

## single-node single-broker

<img width="491" height="203" alt="image" src="https://github.com/user-attachments/assets/6acde79d-0434-464b-84c7-0c2e456642fc" />


```yaml
version: '3.1' # Docker Compose dosya formatı versiyonu.

networks:
  app-tier:    # Konteynerların birbirini görebilmesi için oluşturulan sanal ağın adı.
    driver: bridge # Standart köprü sürücüsü (aynı makinedeki konteynerları bağlar).

services:
  kafka-0-s: # Kafka servisinin adı. Diğer konteynerlar buna bu isimle ulaşır.
    image: public.ecr.aws/bitnami/kafka:3.7 # Kullanılan hazır yazılım paketi (AWS ECR üzerinden).
    networks:
      - app-tier # Bu servisi yukarıda tanımladığımız ağa dahil eder.
    ports:
      - "9092:9092" # [Bilgisayarın Portu] : [Konteyner İçindeki Port]. Dışarıdan erişim sağlar.
    environment:
      # KRaft Ayarları (Zookeeper gerektirmeyen modern Kafka modu)
      - KAFKA_CFG_NODE_ID=0 # Küme içindeki benzersiz kimlik numarası.
      - KAFKA_CFG_PROCESS_ROLES=controller,broker # Bu node hem yönetici (controller) hem veri taşıyıcı (broker).
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0-s:9093 # Seçimlerde oy kullanacak yönetici adresi.
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv # Kümenin ortak benzersiz kimliği.
      
      # Listeners (Dinleyiciler)
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 # Kafka'nın hangi portları dinleyeceği.
      # KRİTİK: Kafka'nın istemcilere (UI gibi) "bana şu adresten ulaş" dediği adres:
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-0-s:9092 
      
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT # Portların hangi güvenlik protokolünü (şifresiz) kullanacağı.
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER # Yönetim trafiği için kullanılacak kanalın adı.
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT # Broker'ların kendi aralarındaki iletişim kanalı.
      - ALLOW_PLAINTEXT_LISTENER=yes # Şifresiz bağlantıya izin ver (Geliştirme ortamı için).

    volumes:
      - kafka_0_data_s:/bitnami/kafka # Verilerin konteyner silinse bile kaybolmaması için bilgisayara kaydedildiği yer.

  kafka-ui-s: # Kafka'yı görsel olarak yönetebileceğin web arayüzü servisi.
    image: "provectuslabs/kafka-ui:latest"
    networks:
      - app-tier
    container_name: "kafka-ui-s"
    ports:
      - "8080:8080" # Tarayıcıdan http://localhost:8080 ile girmemizi sağlar.
    restart: "always" # Hata alıp kapanırsa otomatik olarak yeniden başlatır.
    environment:
      - DYNAMIC_CONFIG_ENABLED=true # Arayüz üzerinden bazı ayarların değiştirilmesine izin verir.
      - KAFKA_CLUSTERS_0_NAME=wizard_test # Arayüzde görünecek küme ismi.
      # KRİTİK: UI'ın Kafka'ya gitmek için kullanacağı adres (Docker ağındaki isim):
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0-s:9092 
    depends_on:
      - kafka-0-s # Kafka açılmadan UI açılmaya çalışmasın (sıralama belirler).

volumes:
  kafka_0_data_s: # Kalıcı veriler için oluşturulan disk alanı tanımı.
    driver: local
```

## Multi Node Zookeeper

<img width="500" height="214" alt="image" src="https://github.com/user-attachments/assets/1b8eab22-1803-4941-aa53-e8e70905a93c" />


