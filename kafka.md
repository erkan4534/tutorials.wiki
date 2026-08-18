## Kafka Cluster

<img width="1216" height="555" alt="image" src="https://github.com/user-attachments/assets/7de4fe8b-2a46-4ed7-bc80-265c62a0e7a0" />

<p>Zookeper hangi broker'ın master olacağını belirler.Ayrıca zookeper hangi brokerları ayaktamı değilmi onları kontrol eder.Yeni kafka versiyonlarında zookeper yoktur, yerine kraft isminde bir yapı vardır.Craft kafka cluster'ın içerisinde konumlanmıştır.Eğer master broker çökerse zookeper veya kraft ayaktaki brokerlar da birini master yapar.</p>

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
      - "9094:9094" # [Bilgisayarın Portu] : [Konteyner İçindeki Port]. Dışarıdan erişim sağlar. Dışarıdaki uygulamanın (IDE) bağlanacağı port
    environment:
      # KRaft Ayarları (Zookeeper gerektirmeyen modern Kafka modu)
      - KAFKA_CFG_NODE_ID=0 # Küme içindeki benzersiz kimlik numarası.
      - KAFKA_CFG_PROCESS_ROLES=controller,broker # Bu node hem yönetici (controller) hem veri taşıyıcı (broker).
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0-s:9093 # Seçimlerde oy kullanacak yönetici adresi.
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv # Kümenin ortak benzersiz kimliği.

      # 1. Kapı isimlerini tanımla,Listeners (Dinleyiciler)
      - KAFKA_CFG_LISTENERS=INTERNAL://:9092,EXTERNAL://:9094,CONTROLLER://:9093

      # KRİTİK: Kafka'nın istemcilere (UI gibi) "bana şu adresten ulaş" dediği adres:
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-0-s:9092,EXTERNAL://localhost:9094 
      
      # Bu isimlerin aslında şifresiz (PLAINTEXT) olduğunu Kafka'ya söyle (Hata burada)
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT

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
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-0:9092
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
      - "9094:9092"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=1
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      # Listeners
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-1:9092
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
      - "9095:9092"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=2
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      # Listeners
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-2:9092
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
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0:9092,kafka-1:9092,kafka-2:9092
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
  app-tier:    # Servislerin birbiriyle konuşabilmesi için oluşturulan özel sanal ağ
    driver: bridge
```

<b>2. Kafka Broker Servisleri (Örnek: kafka-0)</b>

<p>Diğer brokerlar (1 ve 2) da aynı mantıktadır.</p>

```yaml
kafka-0:
    image: public.ecr.aws/bitnami/kafka:3.7 # Bitnami tarafından sağlanan güncel Kafka imajı
    networks:
      - app-tier # Bu servisi oluşturduğumuz sanal ağa dahil et
    ports:
      - "9092:9092" # Dış Dünya Portu : Konteyner İç Portu (Host üzerinden erişim için)
    environment:
      # --- KRaft (Yönetim) Ayarları ---
      - KAFKA_CFG_NODE_ID=0 # Bu broker'ın cluster içindeki benzersiz numarası
      - KAFKA_CFG_PROCESS_ROLES=controller,broker # Bu düğüm hem veri taşır (broker) hem de yönetici (controller) adayıdır
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093,1@kafka-1:9093,2@kafka-2:9093 # Yönetici seçimi için oy verecek tüm düğümlerin listesi
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv # Cluster'ın kimlik kartı (tüm brokerlarda aynı olmalı)
      
      # --- Bağlantı ve Listener Ayarları ---
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 # Kafka'nın içeride hangi portları dinleyeceği (9092 veri, 9093 yönetim)
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-0:9092 # Diğer istemcilere (UI vb.) kendini tanıttığı adres
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT # Protokollerin güvenlik eşleşmesi (Şifresiz bağlantı)
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER # Yönetim trafiği için hangi listener'ın kullanılacağı
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT # Brokerların kendi arasında veri alışverişi yapacağı kanal
      
      # --- Cluster Sağlığı ve Veri Güvenliği ---
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=3 # Tüketici ofsetlerinin kaç kopyasının tutulacağı (3 node olduğu için 3 ideal)
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=3 # İşlem loglarının yedekleme sayısı
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=2 # Bir verinin güvenli sayılması için en az 2 broker'ın onayı şart
    volumes:
      - kafka_0_data:/bitnami/kafka # Verilerin kalıcı olması için diske bağlanan bölüm
```

<b>3. Yönetim Paneli (Kafka UI)</b>

```yaml
kafka-ui:
    image: "provectuslabs/kafka-ui:latest" # Kafka cluster'ını izlemek için görsel arayüz
    networks:
      - app-tier
    container_name: "kafka-ui"
    ports:
      - "8080:8080" # Tarayıcıdan http://localhost:8080 ile erişim sağlar
    restart: "always" # Hata olursa konteyneri otomatik yeniden başlat
    environment:
      - DYNAMIC_CONFIG_ENABLED=true # Arayüz üzerinden dinamik ayar yapabilmeyi açar
      - KAFKA_CLUSTERS_0_NAME=wizard_test # UI üzerinde görünecek cluster ismi
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-0:9092,kafka-1:9092,kafka-2:9092 # UI'ın bağlanacağı broker listesi
    depends_on:
      - kafka-0
      - kafka-1
      - kafka-2 # Kafka brokerları hazır olmadan UI'ı başlatma
```

<b>4. Veri Depolama Alanları (Volumes)</b>

```yaml
volumes:
  kafka_0_data: # kafka-0 için ayrılmış fiziksel disk alanı
    driver: local
  kafka_1_data: # kafka-1 için ayrılmış fiziksel disk alanı
    driver: local
  kafka_2_data: # kafka-2 için ayrılmış fiziksel disk alanı
    driver: local
```

## Producer Design

<img width="874" height="440" alt="image" src="https://github.com/user-attachments/assets/5e1b03d4-d816-46cb-a6f1-6e2e7c360fb3" />

<b><u>Kafka Producer Gönderim Süreci</u></b>

<b>1.Producer Record (Mesaj Oluşturma)</b>

   * Mesaj; Topic, Partition (opsiyonel), Key (opsiyonel) ve Value bileşenlerinden oluşur.

<b>2.Serializer (Serileştirme)</b>

   * Mesajın içeriği (Key ve Value), ağ üzerinden taşınabilmesi için Byte dizilerine dönüştürülür.

<b>3.Partitioner (Bölümlendirme)</b>

   * Partition belirtilmişse: Mesaj doğrudan o bölüme gider.
   * Key varsa: Key hash'lenerek ilgili bölüme yönlendirilir.
   * Hiçbiri yoksa: Yük dengeleme (Sticky Partitioning) ile otomatik seçilir.
   * Not: Partition belirtilmişse Key zorunlu değildir.

<b>4.Record Accumulator & Batching (Gruplama)</b>

   * Mesajlar hemen gönderilmez; Topic ve Partition bazlı kuyruklarda bekletilir.
   * Yüksek performans için mesajlar Batch (grup) haline getirilir.

<b>5.Sender Thread & Broker</b>

   * Hazır olan gruplar arka planda çalışan bir thread ile Kafka Broker'larına iletilir.

<b>6.Sonuç ve Hata Yönetimi</b>

   * Başarılı: Onay (ACK) alınır.
   * Başarısız: Hata geçiciyse yeniden deneme (Retry) yapılır, kalıcıysa istisna (Exception) fırlatılır.

## Producer Guarantees

<img width="896" height="425" alt="image" src="https://github.com/user-attachments/assets/605d2425-932b-4276-8948-ed369857fef5" />

<b>1. Senaryo: acks=0 (NONE)</b>

* İşlem: Producer mesajı yazar ve Broker'dan (Leader) hiçbir yanıt beklemez.
* Hız: En hızlı yöntemdir çünkü onay mekanizması için zaman kaybedilmez.
* Güvenlik: En riskli yöntemdir. Eğer mesaj yolda kaybolursa veya Broker o anda çökerse, Producer'ın bundan haberi olmaz ve veri kaybı yaşanır.

<b>2. Senaryo: acks=1 (LEADER)</b>

* İşlem: Producer mesajı yazar (1). Mesaj, Leader Broker tarafından teslim alındığında ve diske yazıldığında Producer'a bir "ack" (onay) döner (2).
* Hız: Orta seviyededir. Sadece tek bir Broker'ın yazma işlemini tamamlaması beklenir.
* Güvenlik: acks=0'dan daha güvenlidir ancak tam garanti sunmaz. Eğer Leader onay verdikten hemen sonra ama veriyi follower (takipçi) broker'lara kopyalayamadan çökerse, veri yine kaybolabilir.

<b>3. Senaryo: acks=all (veya -1)</b>

<img width="569" height="179" alt="image" src="https://github.com/user-attachments/assets/6979fe3f-4545-4973-b004-e2505e2d9346" />

<p>Kafka'nın en yüksek veri güvenliği seviyesi olan acks=all (veya -1) modunun çalışma mantığını adım adım gösterir. Bu ayar, verinin kaybolmamasını garanti altına almak için tasarlanmıştır.</p>

<b><u>İşte numaralandırılmış adımlara göre açıklama:</u></b>

<b>1. Mesajın Gönderilmesi (Adım 1)</b>

<p>Producer A, mesajı partition'ın Leader'ı olan Broker 101'e gönderir. Leader veriyi teslim alır ve kendi yerel diskine yazar. Ancak bu aşamada henüz iş bitmemiştir; Producer'a onay gönderilmez.</p>

<b>2. Verinin Çoğaltılması (Adım 2)</b>

<p>Leader (Broker 101), kendisine gelen bu veriyi senkronize durumda olan Follower (takipçi) broker'lara (Broker 102 ve Broker 103) iletir. Onların da bu veriyi kendi disklerine yazması beklenir.</p>

<b>3. Follower Onayı (Adım 3)</b>

<p>Broker 102 ve Broker 103, veriyi başarıyla kopyalayıp kaydettikten sonra Leader'a "Veriyi aldım ve sakladım" onayı gönderirler.</p>

<b>4. Nihai Onay (Adım 4)</b>

<p>Leader, tüm In-Sync Replicas (ISR) yani sağlıklı kopyalardan onay geldikten sonra Producer A'ya işlemin tamamen başarılı olduğuna dair son ack (onay) mesajını döner. Artık mesaj kalıcı olarak sisteme işlenmiş sayılır.</p>

<b>Özel Durum: Out of Sync Replica (Broker 104)</b>

Şemanın en altında görülen Broker 104, "out of sync" (senkronizasyon dışı) olarak işaretlenmiştir. Bunun anlamı şudur:

* Broker 104, ya ağ sorunları nedeniyle çok yavaşlamıştır ya da tamamen çökmüştür.
* <b>Kritik Bilgi:</b> acks=all modunda Leader, sadece ISR listesindeki (yani sağlıklı ve güncel) takipçileri bekler. Broker 104 senkronizasyon dışı kaldığı için sistem onun onayını beklemeden süreci tamamlar.

## Delivery Guarantees

<img width="1085" height="375" alt="image" src="https://github.com/user-attachments/assets/932e72a9-daa4-466a-a44f-ad777c19e399" />

<b>1. At Most Once (En Fazla Bir Kere)</b>

<p>Şemada görüldüğü gibi, girişten 1, 2, 3 ve 4 numaralı mesajlar giriyor ancak çıktı kısmında 3 numara kaybolmuş.</p>

* Mantık: Mesaj gönderilir ve "ulaştı mı?" diye bakılmaz. Hata olursa tekrar denenmez.
* Sonuç: Veri kaybı yaşanabilir (Data Loss), ancak verinin asla mükerrer (duplicate) gelmeyeceği garantidir.
* Kullanım Alanı: Verinin çok hızlı akması gereken ve bazı parçaların kaybının kritik olmadığı durumlar (Örn: Canlı video yayını, saniyelik sensör verileri).

<b>2. At Least Once (En Az Bir Kere)</b>

<p>Şemada 2 ve 4 numaralı mesajların ikişer kez (mükerrer) geldiği görülüyor.</p>

* Mantık: Mesaj gönderilir, eğer onay (ack) gelmezse sistem mesajı tekrar gönderir. Mesaj aslında karşıya ulaşmış olsa bile onay mesajı yolda kaybolursa, sistem mesajı bir kez daha gönderir.
* Sonuç: Veri kaybı olmaz ancak kopya veri (Duplicate Data) oluşabilir. Tüketici (Consumer) tarafında bu durumun yönetilmesi (idempotency) gerekir.
* Kullanım Alanı: En yaygın modeldir. Veri kaybının kabul edilemediği çoğu iş uygulamasında kullanılır.

<b>3. Exactly Once (Tam Olarak Bir Kere)</b>

<p>Şemada görüldüğü gibi, giriş neyse çıkış da odur; eksik yok, fazla yok.</p>

* Mantık: En zor ve gelişmiş olanıdır. Kafka'nın "Transaction" (İşlem) özelliğini kullanarak hem mesajın kaybolmamasını hem de hata anında tekrarların temizlenerek sisteme sadece tek bir kopyanın işlenmesini sağlar.
* Sonuç: Veri kaybı yok, mükerrer veri yok. Sistem sanki tek bir makineymiş gibi kusursuz çalışır.
* Kullanım Alanı: Bankacılık sistemleri, finansal raporlama ve hata payının sıfır olması gereken kritik veri işleme süreçleri.

## Örnek Proje (ApacheKafkaEgitim)

https://github.com/erkan4534/ApacheKafkaEgitim