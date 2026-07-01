# 🎬 Streaming Platform Data Warehouse

Bu proje, küresel bir yayın platformu (Netflix/YouTube benzeri) için kullanıcı etkileşim verilerini (izleme, puanlama vb.) iş içgörülerine dönüştürmek amacıyla tasarlanmış bir **Veri Ambarı (Data Warehouse)** modellemesidir.

### 📊 Canlı Tableau Dashboard

İş ekiplerinin platform performansını takip edebilmesi için tasarladığım interaktif gösterge paneli:

[![Tableau Dashboard](./Streaming_Platform_Data_Warehouse.twbx)](https://public.tableau.com/views/Streaming_Platform_Data_Warehouse/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
_(Yukarıdaki görsele tıklayarak dashboard'u canlı olarak inceleyebilirsiniz)_

### 🏗️ Veri Mimarisi (ER Diyagramı)

Analitik sorguları desteklemek üzere Fact ve Dimension tabloları kullanılarak oluşturulan kavramsal veri modeli:

![ER Diyagramı](./streaming_platform_er_diagram.drawio)

### 💻 Analitik SQL Sorguları

Veritabanı üzerinde toplam izlenme etkinlikleri, içerik tamamlama oranları ve aktif kullanıcı sayısı gibi metrikleri hesaplamak için `JOIN`, `SUM`, `AVG`, `COUNT DISTINCT` kullanılarak yazılmış sorgulara [BURADAN (sql_queries.sql dosyasının linkini koy)](./streamin_platform.docx) ulaşabilirsiniz.
