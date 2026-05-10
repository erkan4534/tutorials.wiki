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

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/94d93f0e-70de-4b1a-a5f9-b63d4dbcfa8a" />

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

```yaml
version: '3.1'

networks:
  app-tier:
    driver: bridge

services:
  zookeeper:
    domainname: "zookeeper"
    container_name: "zookeeper"
    image: dhi.io/zookeeper:3-jre23
    networks:
      - app-tier
    ports:
      - "2181:2181"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes

  kafka-0-z:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092:9092"
      - "9093:9093"
    environment:
      - KAFKA_BROKER_ID=0
      - KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_LISTENERS=INSIDE://:9092,OUTSIDE://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=INSIDE://kafka-0-z:9092,OUTSIDE://192.168.1.2:9093
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=INSIDE
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_0_data_z:/bitnami/kafka

  kafka-1-z:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9094:9092"
      - "9095:9093"
    environment:
      - KAFKA_BROKER_ID=1
      - KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_LISTENERS=INSIDE://:9092,OUTSIDE://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=INSIDE://kafka-1-z:9092,OUTSIDE://192.168.1.2:9095
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=INSIDE
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_1_data_z:/bitnami/kafka

  kafka-2-z:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9096:9092"
      - "9097:9093"
    environment:
      - KAFKA_BROKER_ID=2
      - KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - KAFKA_CFG_LISTENERS=INSIDE://:9092,OUTSIDE://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=INSIDE://kafka-2-z:9092,OUTSIDE://192.168.1.2:9097
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=INSIDE
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_2_data_z:/bitnami/kafka

  kafka-ui-z:
    image: "provectuslabs/kafka-ui:latest"
    networks:
      - app-tier
    container_name: "kafka-ui-z"
    ports:
      - "8080:8080"
    restart: "always"
    environment:
      - DYNAMIC_CONFIG_ENABLED=true
      - KAFKA_CLUSTERS_0_NAME=wizard_test
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0-z:9092,kafka-1-z:9092,kafka-2-z:9092
    depends_on:
      - kafka-0-z
      - kafka-1-z
      - kafka-2-z

volumes:
  kafka_0_data_z:
    driver: local
  kafka_1_data_z:
    driver: local
  kafka_2_data_z:
    driver: local
```

### Multi Node Zookeeper yaml açıklaması aşağıdaki gibidir:

<b>1. Ağ ve Zookeeper Yapılandırması</b>

```yaml
networks:
  app-tier:             # Tüm servislerin birbirini görebileceği sanal ağ adı
    driver: bridge      # Docker'ın standart köprü ağ sürücüsü

services:
  zookeeper:
    container_name: "zookeeper"
    image: dhi.io/zookeeper:3-jre23
    networks:
      - app-tier        # Zookeeper bu ağa dahil edildi
    ports:
      - "2181:2181"     # Dış dünyadan Zookeeper'a erişim portu
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes # Şifresiz bağlantıya izin ver (Geliştirme için)
```

<b>2. Kafka Broker Yapılandırması (Örnek: kafka-0-z)</b>

<p>İki broker da (1 ve 2) aynı mantıkla çalışır, sadece portları ve ID'leri farklıdır.</p>

```yaml
kafka-0-z:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092:9092"     # Docker içi haberleşme portu eşlemesi
      - "9093:9093"     # Docker dışı (host) haberleşme portu eşlemesi
    environment:
      - KAFKA_BROKER_ID=0                         # Küme içindeki benzersiz kimlik numarası
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181 # Kafka'nın yönetim için bağlanacağı yer
      - KAFKA_CFG_LISTENERS=INSIDE://:9092,OUTSIDE://:9093 # Hangi kanallardan dinleme yapacağı
      # ADVERTISED_LISTENERS: İstemciye (client) "bana şu adresten ulaş" dediği adres kartviziti:
      - KAFKA_CFG_ADVERTISED_LISTENERS=INSIDE://kafka-0-z:9092,OUTSIDE://192.168.1.2:9093
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT # Şifreleme tipi
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=INSIDE # Broker'lar kendi aralarında INSIDE'ı kullansın
      - ALLOW_PLAINTEXT_LISTENER=yes               # Şifresiz (güvensiz) bağlantıya izin ver
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3 # Veri kopyasının kaç broker'da saklanacağı
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3 # İşlem loglarının yedek sayısı
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2  # En az kaç broker veriyi onaylamalı (güvenlik)
    volumes:
      - kafka_0_data_z:/bitnami/kafka # Verilerin kalıcı olması için bilgisayara bağlanan klasör
```

<b>3. Yönetim Arayüzü (Kafka UI)</b>

```yaml
kafka-ui-z:
    image: "provectuslabs/kafka-ui:latest"
    networks:
      - app-tier
    container_name: "kafka-ui-z"
    ports:
      - "8080:8080"      # Tarayıcıdan erişeceğiniz adres (localhost:8080)
    restart: "always"    # Hata olursa otomatik yeniden başlat
    environment:
      - DYNAMIC_CONFIG_ENABLED=true # Arayüz üzerinden ayar değiştirmeye izin ver
      - KAFKA_CLUSTERS_0_NAME=wizard_test # UI'da görünecek cluster ismi
      # UI, Docker ağının içinde olduğu için brokerlara INSIDE (9092) adreslerinden bağlanır:
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0-z:9092,kafka-1-z:9092,kafka-2-z:9092
    depends_on:          # Kafka servisleri hazır olmadan UI'ı başlatma
      - kafka-0-z
      - kafka-1-z
      - kafka-2-z
```

<b>4. Veri Saklama Alanları (Volumes)</b>

```yaml
volumes:
  kafka_0_data_z: # Docker kapsayıcısı silinse bile mesajların silinmemesini sağlayan 
  kafka_1_data_z: # bilgisayarınızdaki fiziksel depolama alanları.
  kafka_2_data_z:
    driver: local
```
## MUlti Node KRaft

```yaml
version: '3.1'

networks:
  app-tier:
    driver: bridge

services:
  kafka-0:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092:9092"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=0
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      # Listeners
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.1.2:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      # Clustering
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_0_data:/bitnami/kafka
  kafka-1:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=1
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      # Listeners
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.1.2:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      # Clustering
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_1_data:/bitnami/kafka
  kafka-2:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=2
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      # Listeners
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.1.2:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      # Clustering
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2
    volumes:
      - kafka_2_data:/bitnami/kafka

  kafka-ui:
    image: "provectuslabs/kafka-ui:latest"
    networks:
      - app-tier
    container_name: "kafka-ui"
    ports:
      - "8080:8080"
    restart: "always"
    environment:
      - DYNAMIC_CONFIG_ENABLED=true
      - KAFKA_CLUSTERS_0_NAME=wizard_test
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0:9092
    depends_on:
      - kafka-0
      - kafka-1
      - kafka-2

volumes:
  kafka_0_data:
    driver: local
  kafka_1_data:
    driver: local
  kafka_2_data:
    driver: local
```
### Multi Node KRaft yaml açıklaması aşağıdaki gibidir:

<b>1. Genel Ağ Yapılandırması</b>

```yaml
networks:
  app-tier:          # Servislerin birbirini DNS isimleriyle (kafka-0 vb.) bulmasını sağlar.
    driver: bridge   # Docker'ın standart sanal ağ sürücüsü.
```

<b>2. Kafka Broker Servisleri (Örnek: kafka-0)</b>

<p>Diğer brokerlar (1 ve 2) da aynı mantıktadır.</p>

```yaml
kafka-0:
    image: public.ecr.aws/bitnami/kafka:3.7
    networks:
      - app-tier
    ports:
      - "9092:9092"   # BİLGİSAYARININ 9092 portunu bu konteynerin 9092'sine bağlar.
                      # HATA: kafka-1 ve kafka-2'de de "9092" yazmışsın. 
                      # Çakışmaması için 9094:9092 ve 9096:9092 yapmalısın.
    environment:
      # --- KRaft Ayarları (Zookeeper Yerine Geçen Kısım) ---
      - KAFKA_CFG_NODE_ID=0                          # Broker'ın küme içindeki benzersiz ID'si.
      - KAFKA_CFG_PROCESS_ROLES=controller,broker    # Bu cihaz hem veri taşır (broker) hem de yönetir (controller).
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093 
                                                     # Yönetici oylamasına katılacak tüm broker'ların listesi.
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv # Kümenin kimliği (Tüm brokerlarda aynı olmalı).

      # --- Dinleyiciler ve Adresleme ---
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 # Hangi portlardan hangi tip trafik dinlenecek.
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.1.2:9092 
                      # HATA: İstemciye (koduna) verilen "Bana buradan ulaş" kartviziti.
                      # Her broker'ın dış portu farklı olmalı (9092, 9094, 9096 gibi).

      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT # Güvenlik protokol eşlemesi.
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER # Yönetim trafiği için hangi dinleyici ismi kullanılacak.
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT # Broker'lar kendi aralarında hangi kanaldan konuşacak.

      # --- Kümeleme Veri Güvenliği ---
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3 # Veri kopyasının kaç farklı broker'da saklanacağı.
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3 # İşlem kayıtlarının yedek sayısı.
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2  # Sağlıklı çalışma için en az kaç broker hayatta olmalı.
    volumes:
      - kafka_0_data:/bitnami/kafka # Verilerin konteyner silinse bile kalması için diske bağlama.
```

<b>3. Yönetim Paneli (Kafka UI)</b>

```yaml
kafka-ui:
    image: "provectuslabs/kafka-ui:latest"
    networks:
      - app-tier
    container_name: "kafka-ui"
    ports:
      - "8080:8080"  # Tarayıcıdan http://localhost:8080 ile erişim sağlar.
    restart: "always"
    environment:
      - DYNAMIC_CONFIG_ENABLED=true
      - KAFKA_CLUSTERS_0_NAME=wizard_test
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0:9092 # UI'ın kümeye giriş yapacağı ilk adres.
    depends_on:      # Kafka'lar açılmadan UI'ı başlatma.
      - kafka-0
      - kafka-1
      - kafka-2
```

<b>4. Veri Depolama Alanları (Volumes)</b>

```yaml
volumes:
  kafka_0_data: # Bilgisayarında oluşturulan sanal disk alanlarıdır.
  kafka_1_data: # Mesajların fiziksel olarak burada saklanır.
  kafka_2_data:
    driver: local
```